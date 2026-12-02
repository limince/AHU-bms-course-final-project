# 数据集与工况下载

[返回首页](../README.md)

本页提供原始来源入口。选题一统一使用下列已核查文件；选题三的模型参数待教师上传。

## 选题一：CALCE INR 18650-20R（25℃）

- [CALCE 官方电池数据页](https://calce.umd.edu/battery-data)
- 查找 **INR 18650-20R Battery**，选择对应的 25℃ OCV 测试与动态工况资料。
- [25℃ DST 动态工况压缩包](https://web.calce.umd.edu/batteries/data/SP2_25C_DST.zip)：本作业使用其中 `11_05_2015_SP20-2_DST_80SOC.xls`，不使用 50SOC 文件。
- [25℃ 增量 OCV 原始数据](https://web.calce.umd.edu/batteries/data/SP3_25C_IC_OCV_12_2_2015.zip)：解压为 `12_2_2015_Incremental OCV test_SP20-3.xlsx`。
- [SP20-2 初始容量测试（辅助核查）](https://web.calce.umd.edu/batteries/data/SP2_Initial_capacity_10_16_2015.zip)。

### 统一数据口径

1. 电芯型号为 INR 18650-20R，额定容量 **2.0 Ah**，温度 **25℃**。SOC 参考轨迹统一采用额定容量，不自行切换到实测容量归一化。
2. DST 原文件有充电、静置及初始 SOC 调整等前处理。选取 **Step_Index 7 与 8** 构成的动态测试段，从首次 Step_Index 7 开始；该记录的 Data_Point 为 **1917**。动态段含约 1 s 采样，但应使用实际时间差，不假定所有原始记录等间隔。
3. 统一设动态段参考起始 SOC 为 **0.80**；三组估计初值为 **0.80、0.90、0.70**。文件名中的 80SOC 指动态工况准备后的起点，不代表整份表格第一条记录的 SOC。
4. 原表电流以充电为正、放电为负；算法若采用放电为正，应取 `I_dis=-Current(A)`。参考 SOC 按动态段起点的累计容量作差构造：`SOC_ref(k)=0.80+[(Q_charge(k)-Q_charge(0))-(Q_discharge(k)-Q_discharge(0))]/2.0`，容量单位 Ah。该值是课程统一的库仑计量参考，不是传感器直接测得的 SOC 真值。
5. **OCV 文件是 SP20-3，动态文件是 SP20-2。**它们属于同型号、同温度的不同电芯样本。本课题以 SP20-3 的曲线作为该型号的标定参考，报告须说明跨样本 OCV 标定可能产生的模型误差，不得写为同一电芯测试。
6. OCV 工作簿中多个 `Channel_1-006_*` 表连续保存数据，表间存在重叠记录；按 `Data_Point` 检查去重后再拼接。依据脉冲后的静置电压建立 OCV–SOC 关系，不把加载电压直接当作 OCV。

以上文件已实际下载、解压并读取表头与测试步骤核查。原始数据无直接 SOC 字段；参考轨迹需按上述口径构建。
- 下载后保留原始文件名及说明文件，在报告中注明数据来源。

## 选题二：NASA 老化数据

- [NASA PCoE 官方仓库：查找 5. Batteries](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
- [NASA 官方仓库列出的电池数据压缩包](https://phm-datasets.s3.amazonaws.com/NASA/5.+Battery+Data+Set.zip)
- [NASA 数据字段与试验说明](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets)

本作业只使用 B0005、B0006、B0007、B0018。训练集：B0005、B0006；验证集：B0007；测试集：B0018。按任务书说明建立充电特征与放电容量标签的配对，并记录清洗规则和有效循环数。统一使用放电记录的 `Capacity`（Ah）构建标签：`SOH=Capacity/2.0×100%`。NASA 官方说明采用额定容量从 2.0 Ah 衰减至 1.4 Ah 的寿命终点口径；本课程据此采用额定容量归一化，不使用首圈归一化，不强制把超过 100% 的初始值截断为 100%。

## 选题三：标准 UDDS

- [US EPA 官方工况库](https://www.epa.gov/vehicle-and-fuel-emissions-testing/dynamometer-drive-schedules)
- [UDDS 时间—车速原始文本](https://www.epa.gov/sites/default/files/2015-10/uddscol.txt)
- [教师统一车辆参数、模型与约束发布区](../parameters/README.md)

- [下载课程统一 UDDS 车速 CSV](udds_speed.csv?raw=true)

**由学生根据 UDDS 车速和教师统一车辆参数，自行计算负载功率需求曲线。**本仓库提供车速数据，不下发计算完成的功率曲线。报告须展示车速及需求功率曲线，代码须包含完整转换过程。

课程 CSV 字段为 `time_s`（秒）、`speed_mps`（米/秒），已完成单位换算，不要再次乘以 0.44704。EPA 原始文本的车速单位为 mph，使用原始文本时才需乘以 0.44704。

课程 CSV 已与上述 EPA 官方原始文本逐点核对：1370 个采样点，时间 0–1369 s，间隔 1 s。计算时说明加速度差分、端点及仿真区间处理，区分采样点数与持续时间。车辆参数、模型公式与运行约束已在[课程参数页](../parameters/README.md)发布。


官方大体积数据以外部链接提供，本仓库不重复存放。若直链发生变化，可从对应官方入口重新定位。
