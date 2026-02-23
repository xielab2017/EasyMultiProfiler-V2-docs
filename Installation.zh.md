# 安装指南

## 方式1: 一键安装（推荐）

```bash
git clone https://github.com/xielab2017/EasyMultiProfiler-V2.git
cd EasyMultiProfiler-V2
python easy_multi_profiler.py
```

## 方式2: 仅使用网页版

```bash
git clone https://github.com/xielab2017/EasyMultiProfiler-V2.git
cd EasyMultiProfiler-V2/web
pip install flask requests beautifulsoup4 numpy pandas
python app.py
```

然后打开 http://localhost:5000

## 方式3: 仅使用R包

```r
options(repos = c(CRAN = "https://mirrors.tuna.tsinghua.edu.cn/CRAN/"))
if (!requireNamespace("pak", quietly = TRUE)) install.packages("pak")
pak::pak("liubingdong/EasyMultiProfiler")
```

## 系统要求

- **R**: 4.3 或更高版本
- **Python**: 3.8 或更高版本
- **浏览器**: Chrome, Firefox, Safari, Edge

---

[主页](./Home-zh) | [English](./Installation)
