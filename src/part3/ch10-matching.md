# 第 10 章 特征匹配与图像拼接

## 先讲个故事

iPhone 相册的"全景模式":你举着手机慢慢横扫一片风景,**它自动把几十张图无缝拼成一张超宽全景**。怎么做到的?

3 步:
1. **每张图找特征点 + 描述子**(9.1 + 9.2 已学)
2. **在相邻两张图之间认出"同一个点"** ← **本章核心**
3. **算出"图 B 怎么变换才能贴到图 A 上"**(8.2 透视变换)

这一章就讲第 2 步:**特征匹配(Feature Matching)**——给两张图里各几百个点和它们的描述子,**自动连出"哪个对哪个"**。

> 💡 这一章我们写一个 100 行 Rust **端到端 demo**:**两张同一个物体的不同照片** → 用 ORB 找点 → 暴力匹配 → Lowe 比值过滤 → RANSAC 剔除剩余错配 → **画连线图**。这就是 SLAM 前端、扫地机器人定位、全景拼接的"五脏六腑"。

## 装 OpenCV(必经一关)

本章正式上 `opencv` crate(`imageproc` 没有特征匹配)。**这一步会拦住一些人 1~2 小时**,但装好以后所有后续章节都有它撑腰。

### macOS

```bash
brew install opencv
```

### Ubuntu / Debian

```bash
sudo apt-get install libopencv-dev clang libclang-dev
```

### Windows

```bash
# 用 vcpkg(推荐)
vcpkg install llvm opencv4[contrib,nonfree]
# 把 vcpkg 路径加到环境变量(具体看 vcpkg 文档)
```

或下载 [OpenCV 官方 Windows 预编译包](https://opencv.org/releases/),设环境变量 `OPENCV_DIR` 指向解压目录。

### 验证安装

新建 Cargo 项目,`Cargo.toml`:

```toml
[dependencies]
opencv = "0.92"
```

`src/main.rs`:

```rust
use opencv::core::Mat;

fn main() -> opencv::Result<()> {
    println!("OpenCV {} 装上了", opencv::core::CV_VERSION);
    let _m = Mat::default();
    Ok(())
}
```

`cargo run` 打印 OpenCV 版本号 → 装好了。报错的 90% 是 **clang 没装**(`brew install llvm` / `apt install clang`)或者 **找不到 opencv4.pc**(`pkg-config --modversion opencv4` 验证)。

## 第一步:在两张图里找 ORB 特征

```rust
use opencv::{
    features2d::{ORB, ORB_ScoreType, DrawMatchesFlags},
    prelude::*,
    core::*,
    imgcodecs, imgproc,
};

fn detect_orb(img: &Mat, n: i32) -> opencv::Result<(Vector<KeyPoint>, Mat)> {
    let mut orb = <dyn ORB>::create(
        n, 1.2, 8, 31, 0, 2,
        ORB_ScoreType::HARRIS_SCORE, 31, 20,
    )?;
    let mut kps = Vector::<KeyPoint>::new();
    let mut desc = Mat::default();
    orb.detect_and_compute(img, &Mat::default(), &mut kps, &mut desc, false)?;
    Ok((kps, desc))
}
```

> ⚠ `ORB::create` 的参数太多容易踩坑。**第一个参数 n** 是"最多保留多少个关键点",其他默认值即可。

## 第二步:暴力匹配(BFMatcher)

**最朴素的匹配**:对图 A 的每个描述子,**遍历图 B 所有描述子,找汉明距离最小的那个**——这就是 Brute-Force(BF)。

```rust
use opencv::features2d::{BFMatcher, DescriptorMatcher};

fn match_orb(d1: &Mat, d2: &Mat) -> opencv::Result<Vector<DMatch>> {
    // NORM_HAMMING 因为 ORB 是二进制描述子
    let matcher = BFMatcher::create(NORM_HAMMING, false)?;
    let mut matches = Vector::<DMatch>::new();
    matcher.train_match(d1, d2, &mut matches, &Mat::default())?;
    Ok(matches)
}
```

每个 `DMatch` 含:
- `query_idx`:图 A 里第几个点
- `train_idx`:图 B 里第几个点
- `distance`:汉明距离(0~256,越小越像)

## 第三步:**Lowe Ratio Test**——干掉一半假阳性

朴素 BF 匹配会很多**错配**——比如两个完全不同的角刚好描述子相近。

**Lowe 的经典技巧**:对图 A 每个点找**前 2 个**最近邻 a 和 b。**只有 a 远比 b 近** 才认。具体:`a.distance / b.distance < 0.75` 才保留。

```rust
fn match_with_ratio(d1: &Mat, d2: &Mat, ratio: f32)
    -> opencv::Result<Vec<DMatch>>
{
    let matcher = BFMatcher::create(NORM_HAMMING, false)?;
    let mut knn = Vector::<Vector<DMatch>>::new();
    matcher.knn_train_match(d1, d2, &mut knn, 2, &Mat::default(), false)?;
    let mut good = Vec::new();
    for m in knn.iter() {
        if m.len() >= 2 {
            let a = m.get(0)?;
            let b = m.get(1)?;
            if a.distance < ratio * b.distance {
                good.push(a);
            }
        }
    }
    Ok(good)
}
```

`ratio = 0.75` 是 Lowe 论文给的经验值。**这一步通常能砍掉 30~70% 的错配**。

## 第四步:**RANSAC** 剔除剩下的错配

ratio test 之后还会有 **几何上不对** 的错配——比如两张图里的 ORB 描述子刚好相近,但**位置不可能对应**(一个在天空,一个在地上)。

**RANSAC**(Random Sample Consensus,随机一致性采样):

```text
重复 N 次:
  ① 从匹配里 随机抽 4 对
  ② 用这 4 对解透视矩阵 H(回忆 8.2)
  ③ 用 H 把图 A 所有匹配点变换到图 B 看落在哪
  ④ 落点和实际匹配点差距 < 阈值的 = "inliers"
取 inliers 最多的那次 H,把 outliers 全部丢掉
```

OpenCV 一行调用:

```rust
use opencv::calib3d;

fn ransac_filter(
    pts1: &[(f32, f32)],
    pts2: &[(f32, f32)],
) -> opencv::Result<(Mat, Vec<bool>)> {
    let pts1_mat = Mat::from_slice_2d(&pts1.iter()
        .map(|&(x, y)| vec![x, y]).collect::<Vec<_>>())?;
    let pts2_mat = Mat::from_slice_2d(&pts2.iter()
        .map(|&(x, y)| vec![x, y]).collect::<Vec<_>>())?;

    let mut mask = Mat::default();
    let h = calib3d::find_homography(
        &pts1_mat, &pts2_mat,
        calib3d::RANSAC,
        3.0,                 // 重投影误差阈值(像素)
        &mut mask,
        2000,                // 最大迭代次数
        0.995,               // 置信度
    )?;

    // mask 里 1 = inlier,0 = outlier
    let n = mask.rows();
    let mut keep = vec![false; n as usize];
    for i in 0..n {
        keep[i as usize] = *mask.at::<u8>(i)? != 0;
    }
    Ok((h, keep))
}
```

**RANSAC 通常再砍掉一半错配**,留下来的几乎全是真匹配。**这就是为什么生产 pipeline 是"BF → Ratio → RANSAC"三连,缺一不可**。

## 完整 demo:**画两张图的连线**

```rust
use opencv::{
    core::{Mat, KeyPoint, Vector, Scalar},
    features2d::{DrawMatchesFlags, draw_matches},
    imgcodecs, imgproc,
    prelude::*,
};

fn main() -> opencv::Result<()> {
    let img1 = imgcodecs::imread("a.jpg", imgcodecs::IMREAD_GRAYSCALE)?;
    let img2 = imgcodecs::imread("b.jpg", imgcodecs::IMREAD_GRAYSCALE)?;

    // ① 检测 + 描述
    let (kps1, desc1) = detect_orb(&img1, 1000)?;
    let (kps2, desc2) = detect_orb(&img2, 1000)?;
    println!("img1 {} 个点, img2 {} 个点", kps1.len(), kps2.len());

    // ② BF + Lowe Ratio
    let good = match_with_ratio(&desc1, &desc2, 0.75)?;
    println!("Ratio test 后剩 {} 对", good.len());

    // ③ RANSAC(取出对应点列)
    let pts1: Vec<(f32, f32)> = good.iter().map(|m| {
        let p = kps1.get(m.query_idx as usize).unwrap().pt();
        (p.x, p.y)
    }).collect();
    let pts2: Vec<(f32, f32)> = good.iter().map(|m| {
        let p = kps2.get(m.train_idx as usize).unwrap().pt();
        (p.x, p.y)
    }).collect();
    let (_h, keep) = ransac_filter(&pts1, &pts2)?;
    let final_matches: Vec<DMatch> = good.iter().zip(keep.iter())
        .filter(|(_, k)| **k)
        .map(|(m, _)| *m)
        .collect();
    println!("RANSAC 后剩 {} 对", final_matches.len());

    // ④ 画出连线图
    let final_vec: Vector<DMatch> = final_matches.iter().copied().collect();
    let mut out = Mat::default();
    draw_matches(
        &img1, &kps1,
        &img2, &kps2,
        &final_vec, &mut out,
        Scalar::new(0.0, 255.0, 0.0, 0.0),    // 连线绿色
        Scalar::new(0.0, 0.0, 255.0, 0.0),    // 单点红色
        &Vector::new(),
        DrawMatchesFlags::DEFAULT,
    )?;
    imgcodecs::imwrite("matches.png", &out, &Vector::new())?;
    Ok(())
}
```

打开 `matches.png`——**两张图并排,中间一堆绿色连线把"同一个点"连起来**。这就是 CV 高光时刻。

## 加分项:**iPhone 全景模式的内部 1 行**

OpenCV 把上面所有步骤打包成一个 `Stitcher`,**3 行实现全景拼接**:

```rust
use opencv::stitching::{Stitcher, Stitcher_Mode};

fn main() -> opencv::Result<()> {
    let mut stitcher = Stitcher::create(Stitcher_Mode::PANORAMA)?;
    let mut imgs = Vector::<Mat>::new();
    imgs.push(imgcodecs::imread("a.jpg", imgcodecs::IMREAD_COLOR)?);
    imgs.push(imgcodecs::imread("b.jpg", imgcodecs::IMREAD_COLOR)?);
    imgs.push(imgcodecs::imread("c.jpg", imgcodecs::IMREAD_COLOR)?);

    let mut pano = Mat::default();
    let status = stitcher.stitch(&imgs, &mut pano)?;
    println!("拼接状态: {:?}", status);
    imgcodecs::imwrite("pano.jpg", &pano, &Vector::new())?;
    Ok(())
}
```

内部就是:特征匹配 → H 估计 → 多波段融合 → 曝光补偿 → 接缝优化。每一步在本书前面章节都见过缩影。

## 工业用途

- **大幅面扫描**:工业相机视场小,横向扫一片再拼成大图
- **航拍测绘**:无人机飞一片地后正射拼图
- **AR**:从多张图重建场景
- **缺陷复检**:零件多角度图拼成"全景表面图"
- **SLAM 前端**:相邻帧匹配 → 算相机运动 → 持续定位

---

## 练习(带答案)

### 练习 1:**最小可跑路径**

拍**两张同一书架的不同角度**,跑完整 demo,看连线图。

<details>
<summary>👀 点开看答案</summary>

直接跑上面 main。**期望**:`matches.png` 上几十条绿线整齐地把"同一本书的同一个点"连起来。

**典型数字**(1080p 图):

```
img1 1000 个点, img2 1000 个点
Ratio test 后剩 220 对
RANSAC 后剩 145 对
```

**意义**:1000 个候选点,经过两层过滤,只剩**最可信的 145 对**——这就是 SLAM / 拼接系统真正用的"骨架"。

</details>

### 练习 2:**故意拍两张完全不同的图**

A = 书架,B = 一只猫。跑完整 demo。

<details>
<summary>👀 点开看答案</summary>

**期望**:

```
Ratio test 后剩 18 对
RANSAC 后剩 4 对
```

或者 RANSAC 报"无法估计 H"。**意义**:两张完全不同的图,经过 ratio + RANSAC 后**几乎清空**——这就是"几何一致性"过滤的威力,假阳性自动归零。

**生产应用**:**判断两张图是不是同一物体** —— 看 RANSAC 后的 inlier 数。inlier > 30 = 是;< 10 = 不是。Mac 照片"重复图查找"就是这套。

</details>

### 练习 3:**调 Lowe ratio 的影响**

固定一对图,把 ratio 从 0.5 试到 0.9,看每档剩多少对。

<details>
<summary>👀 点开看答案</summary>

**期望(典型)**:

| ratio | 留下对数 |
|---|---|
| 0.5 | 80 |
| 0.65 | 150 |
| **0.75** | **220** |
| 0.85 | 380 |
| 0.95 | 760 |

**结论**:
- ratio 小 → **少而精**,几乎没错配,但点少 RANSAC 也估不准
- ratio 大 → 点多但杂质多,RANSAC 要扛压
- **0.7~0.75 是 90% 场景的甜区**

</details>

## 下一节

下一节(ch11)讲两个不需要"描述子"的经典套路:**模板匹配**(在大图里找小 logo)和 **Hough 变换**(找直线 / 圆)——它们是没有 ORB/SIFT 时代的"前辈方法",到现在工业里依然好用。学完之后,Part 3(经典特征匹配)就完整了。
