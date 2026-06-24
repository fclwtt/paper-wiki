# Changelog

## [2026-06-24] schema-update | v0.1 → v0.2 + Paper 1 重生成
用户反馈驱动 Schema 校准：
- 合并 FOC + SVPWM → "FOC磁场定向控制体系"
- 清理冗余标签（BLDC/矢量控制/PID/模糊控制/毕业设计）
- 新增工程属性标签（电机调速/功率驱动/能耗优化/双闭环控制）
- 修复双向链接遗漏（STM32↔硬件、双闭环↔FOC&PID、能效↔PID）
- 拆分 4 个工程专属页面（方案选型/软件实现/测试方法/实验结果）
- 新增写作映射规则（引言/方案/测试/讨论各章节素材来源）
- 页面数：9 → 13

## [2026-06-24] ingest | 基于STM32的无人机无刷电机自适应PID调速与能耗优化系统设计
Path B 第1篇：纯涌现模式（v0.1 Schema）。
生成 9 个Wiki页面：论文摘要、FOC、模糊自适应PID、STM32F103C8T6、无刷电机、双闭环控制、能效优化、SVPWM、硬件架构。
无预设标签，所有分类和链接由LLM从论文内容自然生成。

## [2026-06-24] ingest | Paper 2: 四轮阿克曼模态智能小车 + Paper 3: 智能摄像头拍照取证
Path B 第2-3篇：严格按Schema v0.2执行，不做中途修正。

Paper 2 生成 8 个新页面（论文摘要、阿克曼转向几何、反阿克曼转向机构、位置式PID、方案选型、软件实现、测试方法、实验结果）。机械结构力学分析和有限元仿真内容暂归concept类型——v0.2无专用页面类型。

Paper 3 生成 12 个新页面（论文摘要、4实体页[OV2640/ESP8266/PIR/LCD]、3概念页[JPEG/MQTT/PIR检测]、方案选型、软件实现、测试方法、实验结果）。

共享实体 [[STM32F103C8T6]] 扩展至三篇论文共用。
三篇总页面数：34。

Schema偏差记录（详见图纸_index.md）：
- v0.2四项核心工程类型全部适配三篇 ✅
- 实体消歧准确（STM32三篇共享、位置式PID≠模糊PID）✅
- 标签泛化良好（电机标签自动脱落、视觉/通信新标签自动生成）✅
- 写作映射复用性验证通过 ✅
- 缺失类型：mechanical-design, simulation-analysis（Paper 2独有内容）

## [2026-06-24] schema-update | v0.2 → v0.3
基于第2-3篇验证结果，双方共识升级：

新增 3 个页面类型：
- mechanical-design（机械结构设计+受力分析，触发阈值≥2000字）
- simulation-analysis（三维建模+有限元仿真，触发阈值≥2000字）
- issue-debug（故障排查+踩坑记录，触发阈值≥1000字）

新增规则体系：
- type + category 双层标签（category多值、非必填、不预设枚举）
- 类型注册三大约束：触发阈值、层级归属、反向淘汰（含人工否决权+连续两次否决豁免）
- 实体消歧歧义分级：≥0.9批量 / 0.7-0.9立刻推送 / 0.5-0.7挂起动态更新 / <0.5不合并
- 新增可调参数表（10项参数全部参数化、纳入定期审计范围）

写作映射规则重写：
- 改为按写作章节维度组织（非页面类型维度）
- 新增 方案设计.实现细节、测试.仿真验证、讨论.常见问题与调试、工作中.算法对比
- 支持跨页面类型素材整合，单条规则对应一个写作片段

全量保留 v0.2 内容：核心约束(5条)、颗粒度规则、标签规范、链接规则、整合提案机制(3级)、目录演化规则。

## [2026-06-24] schema-update | v0.3 → v0.3.1（写作调用测试微调）
基于写作调用测试暴露的偏差，双方共识微调：

1. simulation-analysis 加入「方案设计.实现细节」映射，category=design-verification 过滤
2. 溯源标注三级规范写入核心约束：[论文X, §Y] 直接引用 / [归纳] 跨篇归纳 / [推论] LLM推断
3. 补提取三篇 issue-debug 页面，校验与 experimental-results 边界纯净度
   - Paper 1: 调试与问题-无人机电机（内容较薄，无独立调试章节）
   - Paper 2: 调试与问题-智能小车（3项缺陷+分模块调试+软件调试）
   - Paper 3: 调试与问题-智能摄像头（脱机+联机+软件调试+防误触+断网重连）
4. Paper 2 experimental-results 移除缺陷表格（移至 issue-debug），消除双份存放

三篇总页面数：37（新增3个 issue-debug 页面）

## [2026-06-24] ingest | Paper 4: 人脸识别快递柜
批量录入第4篇，按 v0.3.1 Schema 严格处理，不做中途修正。
生成 8 个新页面：论文摘要、MaixCam实体、方案选型、软件实现、测试方法、实验结果、调试与问题。
新增实体：MaixCam摄像头模组（人脸识别专用CMOS+AI处理芯片）。
共享实体扩展：STM32F103C8T6（第4篇角色）、ESP8266 WiFi模块（快递柜远程通信）。
新标签自然生成：人脸识别、OpenCV、快递柜、LBPH、活体检测、MaixCam。
类型膨胀：0新增type（全部复用v0.3.1已有10种type）。
4篇总页面数：45（含index+changelog）。

## [2026-06-24] ingest | Paper 5: 宠物智能项圈
批量录入第5篇，按 v0.3.1 Schema 严格处理，不做中途修正。
生成 11 个新页面：paper-summary + 6 entity（ATGM336/SIM900A/DS18B20/MPU6050/WT588D/OLED）+ design-rationale + software-implementation + testing-methodology + experimental-results + issue-debug。
共享实体扩展：STM32F103C8T6（第5篇角色：宠物可穿戴设备）。
新标签自然生成：宠物项圈、GPS/北斗、GPRS、体温监测、姿态检测、可穿戴设备、电子围栏、语音播报。
类型膨胀：0新增type（10种type全部复用，含GPRS/语音/生物传感等新子领域）。
5篇总页面数：57（55内容页 + index + changelog）。

## [2026-06-24] ingest | Paper 6: 车内遗留孩童监测预警系统
批量录入第6篇，按 v0.3.1 Schema + 语义优先边界规则严格处理。
生成 9 个新页面：paper-summary + 4 entity（BC26/HC-SR501/JW-01/SW-420+DHT11）+ design-rationale + software-implementation + testing-methodology + experimental-results + issue-debug。
新实体：BC26 NB-IoT、HC-SR501 PIR、JW-01 CO₂ NDIR、SW-420震动、DHT11温湿度。
实验结果的故障内容已按语义优先原则仅归入 issue-debug，无内容串类。
类型膨胀：0新增type（NB-IoT通信/CO₂传感/震动检测等全新子领域仍被现有type覆盖）。
6篇总页面数：67（65内容页 + index + changelog）。

## [2026-06-24] ingest | Paper 7-9: 锂电保护+车辆防盗+OpenMV视觉
连续批量录入第7-9篇，按 v0.3.1 Schema + 语义优先边界规则。

**Paper 7: 锂电池保护系统**（6页）
新实体：ACS712霍尔电流传感器。新子领域：电力电子/BMS。类型膨胀：0。

**Paper 8: 车辆防盗系统**（6页）  
新实体：HX711(24位ADC应变片)、ASRPRO(离线语音识别+播报)。共享实体：HC-SR501/SW-18010/ESP8266/OLED。类型膨胀：0。

**Paper 9: OpenMV视觉垃圾拾取小车**（5页）
**首家使用STM32F407VET6**（Cortex-M4/120MHz/512KB Flash），打破此前6篇全为F103的局面。新实体：STM32F407VET6、OpenMV视觉模块、HC-SR04超声波、ESP32-WROVER-E。新子领域：机器视觉+嵌入式机器人。类型膨胀：**0**（视觉算法类内容归入software-implementation，未触发新增type）。

三篇合计新增17页。
9篇总页面数：79（77内容页 + index + changelog）。类型膨胀率：连续9篇为0。
