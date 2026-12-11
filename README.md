<div align="center">

# 陈子政 · Chen Zizheng

2027 届 · 米什科尔茨大学（匈牙利）· 计算机科学本科

**Java · C / C++ · Python · SQL · Unity / C#**

</div>

有AI的世界真的很棒。

## 项目

[AI 与模型](#ai-projects) · [后端与系统](#backend-projects) · [测试与联调](#testing-projects) · [数据工程与分析](#data-projects) · [游戏开发](#game-projects)

<a id="ai-projects"></a>

## 🧠 AI 应用与模型实践

<table>
<tr>
<td width="50%" valign="top">

### 📚 doc-agent · 能拒答的文档问答 Agent

`Java` · `BM25` · `DeepSeek API` · `pytest`

把八个仓库的 README 切成段落，模型只能通过检索、展开原文、查数字表三个工具取材料；引用不在本轮检索结果里的答案降级成拒答。40 条评测里 38 条通过，两条没过的都是模型自己心算了百分比。

<sub>[代码、评测与拒答示例 →](https://github.com/Chen-zizheng/doc-agent)</sub>

</td>
<td width="50%" valign="top">

### 🎯 JobRadar · 校招岗位雷达

`Python` · `FastAPI` · `Streamlit` · `大模型 API`

抓取校招岗位，先按关键词粗筛，再结合简历评分，在页面里筛选查看。评分进度按公司保存，接口测试覆盖查询、鉴权和记录更新。

<sub>[代码与使用方法 →](https://github.com/Chen-zizheng/job-radar)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔩 steel-defect-yolo · 钢材表面缺陷检测

`YOLOv8n` · `PyTorch` · `ONNX Runtime`

6 类 1800 张 200×200 灰度图，按 1458 / 162 / 180 切分；test 上 mAP50 0.72，逐类从 patches 的 0.94 到 crazing 的 0.42。导出的 ONNX 在 CPU 上单张 p50 9.8 ms，101.9 FPS。

<sub>[代码、指标与曲线 →](https://github.com/Chen-zizheng/steel-defect-yolo)</sub>

</td>
<td width="50%" valign="top">

### ⚡ llm-serving · vLLM 并发压测

`vLLM` · `Qwen2.5-1.5B` · `TTFT` · `吞吐`

本地起 vLLM 服务，按并发 1 / 4 / 8 打请求，量首字延迟与输出吞吐：TTFT p50 从 33 ms 涨到 60 ms，吞吐从 65 tok/s 升到 451 tok/s。

<sub>[代码、压测数据与踩坑 →](https://github.com/Chen-zizheng/llm-serving)</sub>

</td>
</tr>
</table>

<a id="backend-projects"></a>

## ⚙️ 后端与系统

<table>
<tr>
<td width="50%" valign="top">

### 🎫 工单管理系统

`Java 17` · `Spring Boot` · `MyBatis` · `JUnit 5`

建单、派单、状态流转和统计，配有网页看板。派单通过版本号检查并发冲突，接口用例覆盖状态变更和异常请求。

<sub>[代码与运行方法 →](https://github.com/Chen-zizheng/ticket-service)</sub>

</td>
<td width="50%" valign="top">

### 🚚 logpipe · TCP 日志采集器

`C++17` · `epoll / WSAPoll` · `多线程` · `CMake`

接收 TCP 日志，按行解析后放入有界队列，再批量写盘和轮转文件。Linux 与 Windows 使用不同的网络事件接口，共用解析和写盘逻辑。

<sub>[代码与压测记录 →](https://github.com/Chen-zizheng/logpipe)</sub>

</td>
</tr>
</table>

<a id="testing-projects"></a>

## 🧪 测试与联调

<table>
<tr>
<td width="50%" valign="top">

### 🔍 XSS 扫描与评测工具

`Python` · `静态污点分析` · `大模型 API` · `pytest`

分析 JavaScript 中的输入来源和危险调用，在浏览器页面里显示风险位置与传播路径。另有自建语料，用来比较静态分析和模型补充方案。

<sub>[代码、界面与评测 →](https://github.com/Chen-zizheng/xss-taint-scanner)</sub>

</td>
<td width="50%" valign="top">

### 🚦 pytest-gate · 测试门禁插件

`Python` · `pytest` · `pytester`

给 pytest 增加用例分级、失败重跑和 JSON 汇总，通过失败数阈值控制退出状态。

<sub>[插件用法与测试 →](https://github.com/Chen-zizheng/pytest-gate)</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 robotlink · 机器人通信联调

`Python` · `TCP 帧协议` · `状态机` · `故障注入`

模拟客户端与机器人本体通信，通过代理注入丢包、重复和断连，观察重试、急停与任务状态变化。

<sub>[协议、代码与联调记录 →](https://github.com/Chen-zizheng/robotlink)</sub>

</td>
<td width="50%" valign="top">

### 🧪 canfault · CAN 故障注入

`Python` · `python-can` · `vcan` · `pytest`

对 CAN 报文做回放、故障注入和模糊测试，配有模拟 ECU、异常记录与复现工具。

<sub>[代码与实验记录 →](https://github.com/Chen-zizheng/canfault)</sub>

</td>
</tr>
</table>

<a id="data-projects"></a>

## 📊 数据工程与分析

<table>
<tr>
<td width="50%" valign="top">

### 📊 电商销售 BI 仓库

`MySQL` · `pandas` · `SQLAlchemy` · `FastAPI`

从模拟订单数据建立星型模型，完成增量装载、数据质量检查和源仓对账，再通过销售看板查看指标。

<sub>[代码、数据口径与看板 →](https://github.com/Chen-zizheng/ecom-bi-warehouse)</sub>

</td>
<td width="50%" valign="top">

### 📈 用户漏斗与留存

`MySQL` · `pandas` · `matplotlib` · `FastAPI`

用模拟埋点数据分析浏览到支付的会话漏斗、渠道差异和 cohort 留存，输出图表与可打印的分析报告。

<sub>[分析过程与报告 →](https://github.com/Chen-zizheng/user-funnel-retention)</sub>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🧮 metric-agent · 中文问数工具

`Python` · `MySQL` · `FastAPI` · `YAML`

用 YAML 定义指标和维度，将中文问题转换为模板 SQL，查询结果附计算口径和 SQL。

<sub>[代码与问数示例 →](https://github.com/Chen-zizheng/metric-agent)</sub>

</td>
</tr>
</table>

<a id="game-projects"></a>

## 🎮 游戏开发

<table>
<tr>
<td width="50%" valign="top">

### 🎴 CardGame · 时间轴卡牌 Roguelike

`Unity（团结引擎）` · `C#` · `UGUI` · `DOTween`

一格一秒的时间轴：牌要占格，敌人的招式也占格，算的是这一击落在第几格。双职业、十层地图、24 张卡与玻璃卡框，另有教学关、市场原型和六态立绘。600 局模拟通关率 42.2%。

<sub>[项目介绍 →](https://github.com/Chen-zizheng/CardGame) · [Windows 下载](https://github.com/Chen-zizheng/CardGame/releases)</sub>

</td>
<td width="50%" valign="top">

### 🕹️ PixActionGame · 像素横版动作

`Unity` · `C#` · `Animator` · `ShaderLab`

围绕一场 Boss 战实现移动、跳跃、冲刺与近战攻击，配有伤害判定、血条、受击闪色和跟随镜头。

<sub>[项目介绍与运行方法 →](https://github.com/Chen-zizheng/PixActionGame)</sub>

</td>
</tr>
</table>

## 使用的技术

| 方向 | 工具与技术 |
| :-- | :-- |
| 后端 | Java、Spring Boot、MyBatis；Python、FastAPI |
| 测试 | pytest、JUnit 5 / MockMvc、GitHub Actions |
| 系统 | C / C++、Linux、网络 I/O、多线程、CMake |
| 数据 | SQL、MySQL、pandas、matplotlib |
| 游戏 | Unity（团结引擎）、C#、UGUI、DOTween |
| 检索 | BM25、工具调用、引用校验、拒答策略 |
| 视觉 | YOLOv8、ONNX 导出、CPU 推理延迟测量 |
| 服务 | vLLM 部署、并发压测、TTFT / 吞吐 |

---

**联系我** · [chenzizheng2026@163.com](mailto:chenzizheng2026@163.com) · 微信 18133455482
