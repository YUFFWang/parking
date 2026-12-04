# 18个停车轨迹优化MPS实例

[下载MPS压缩包（约1.66 GB）](https://github.com/YUFFWang/parking-mps-18-20261204/releases/download/v2026.12.04-goal10cm/18_mps_no_corridor_goal10cm.zip) · [Release页面](https://github.com/YUFFWang/parking-mps-18-20261204/releases/tag/v2026.12.04-goal10cm)

包含ParkBench 16例、TPCAP 2例，共18个独立的连续QCQP MPS。解压后的MPS合计约13.84 GB。

- 后轴终点位置容差10 cm，航向容差3°，步长0.1 s；逐例停车时长30–55 s，见[模型规模表](model_sizes.txt)。
- 安全间隙：场景1738999994142091808为0，其余17例为1 cm。零间隙仍保留分离约束，允许边界接触。
- 取消参考路径硬走廊，不添加参考路径跟踪代价；保留原LQR目标。
- 车辆几何和转角限值按对应数据集；ParkBench采用论文裁角八边形及作者过滤后的障碍点云。
- 共15,599,265个变量、51,733,985条约束；原生变量界不重复展开计数。

本批仅导出模型，没有运行GIPM/COPT求解，也未声明存在可行轨迹。已核对导出器系数、COPT读写、逐例参数、结构计数、目标块、避障右端、ZIP CRC和SHA256。压缩包包含完整模型输入、筛选证据、参数说明及代码快照。

大文件位于Release附件中；仓库中的`model_sizes.json`、`model_sizes.txt`和`SHA256SUMS`可直接查看。

压缩包SHA256：

```text
23e3153bf9222e13c1a51830f9a43f6bb143d773ebba11d4e5fe3f328da986b6  18_mps_no_corridor_goal10cm.zip
```

