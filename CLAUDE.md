# 科研论文内容

## 项目 1：藻类生长模型与分岔分析

### 模型方程
```
dP/dt = r*P*(1-P/K) - a*P^2/(h^2+P^2)*Z + I/(KI+I) + L
dZ/dt = b*a*P^2/(h^2+P^2)*Z - m*Z
```

### 参数（论文表 4.2）
```
r=0.8, K=10.0, a=1.2, h=1.0, b=0.5, m=0.4, KI=100, L=0.1
```

### 关键公式
- Pc = h*sqrt(m/(b*a-m)) — 常数
- Zc = (b/m)*(r*Pc*(1-Pc/K) + C) — 共存态藻类密度
- C = I/(KI+I) + L — 环境输入项
- A = r*(1-2*Pc/K) - 2*a*h^2*Pc*Zc/(h^2+Pc^2)^2 — Hopf 分岔判定
- Hopf 分岔点：I ≈ 17.05

### 核心文件
- `D:\科研论文内容\2026科研内容\shuicao.ode` — XPPAUT ODE 文件（参数已修正）
- `C:\Users\10074\Desktop\algal_bifurcation.py` — 分岔图/相图（4+8面板）
- `C:\Users\10074\Desktop\algal_Z_timeseries.py` — Z(t) 时间序列（3×3图）
- `C:\Users\10074\Desktop\check_limit_cycle.py` — 极限环振幅分析
- `C:\Users\10074\Desktop\algal_ode45_Z_vs_I.m` — MATLAB ode45 版本
- `E:\qq下载内容\毕业论文_huxukun_双参数.tex` — I-L 双参数分岔论文（LaTeX）

### 发现规律
- 超临界 Hopf 分岔，极限环振幅从 0→增长，I 越小振幅越大
- 极限环在 I<17.05 持续存在，不会消失

## 项目 2：抑郁症+ANN 文献综述

### 核心文件
- `D:\科研论文内容\2026科研内容\抑郁症_ANN_文献综述_v2.docx` — Word 文献综述（含 DOI）
- `D:\科研论文内容\2026科研内容\抑郁症_ANN_文献综述.pptx` — PPT（26页）
- `C:\Users\10074\Desktop\create_review.py` — Word 生成脚本
- `C:\Users\10074\Desktop\create_ppt.py` — PPT 生成脚本
- `D:\科研论文内容\2026科研内容\papers\` — 已下载论文（仅 [7] MaK_2024）

### 20 篇参考文献 DOI 已全部获取
- [1-6] 胡海岚团队：Nature/Cell/Science（2018-2025）
- [7] Ma K, Gu H, Jia Y. Cognitive Neurodynamics, 2024. DOI: 10.1007/s11571-023-09960-0
- [8] Fedorov et al. bioRxiv, 2025. DOI: 10.1101/2025.01.23.634464
- [9,10] 胡海岚团队中国专利 CN114081494B, CN114403899A
- [11-20] DL/SNN 诊断方法论文

### 论文下载状态
- 仅 [7] 成功下载（Springer 无 Cloudflare 限制）
- 其余付费墙/Cloudflare 反爬，需手动通过浏览器 DOI 下载

## Python 脚本规范
- 数值积分：`scipy.integrate.solve_ivp(method='RK45', rtol=1e-9, atol=1e-12)`
- 中文字体：`rcParams['font.sans-serif'] = ['Microsoft YaHei', 'SimHei']`
- 统一使用 `$env:PYTHONIOENCODING = "utf-8"` 运行
- 避免 Unicode 上标字符（U+207B, U+00B3），用 LaTeX math mode
