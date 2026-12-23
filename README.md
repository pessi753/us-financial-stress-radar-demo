# US Financial Stress Radar | 美国金融压力雷达

**Portfolio edition · 作品展示版 · Offline synthetic demonstration**

面向金融学习与研究的多指标压力监测工具。将 19 个指标划分为 5 个模块，利用历史分位、变化和跨市场确认规则构建金融压力读数，并以三种深度输出中文报告。

> **本仓库不发布实时行情。** 下图和全部演示报告由确定性人工数据生成，不对应任何真实市场日期、投资建议或危机概率。真实运行与此公开版本隔离。

![Synthetic demonstration dashboard](examples/demo-dashboard.svg)

## 项目结构与研究思路

| 模块 | 权重 | 观察方向 |
|---|---:|---|
| Funding | 25% | 美元隔夜融资利率差 |
| Credit | 30% | 信用利差、评级分层 |
| Banking | 20% | 银行流动性与信贷 |
| Market | 15% | 波动率、金融条件、跨市场确认 |
| Macro | 10% | 收益率曲线及实际利率 |

- **方法**：统一观测时间与单位，计算历史分位及压力评分；区分日频和周频；过期、缺失数据不冒充正常。
- **边界**：金融压力读数是启发式相对指标，不是危机概率；相关共现不是因果证据。
- **工程**：Python 3.10+ 标准库，指标配置与计算逻辑分离，Markdown + JSON 输出及自动化测试。
- **文档**：[方法论](references/methodology.md) · [数据来源](references/sources.md) · [代码](scripts/radar.py) · [指标注册表](registry.json)

## 三种报告

三种模式仅改变表达深度，评分一致。以下均为人工模拟数据。

| 模式 | 适用读者 | 示例 |
|---|---|---|
| Beginner | 零基础读者 | [小白版](examples/demo-2026-09-23-beginner.md) |
| Intermediate | 有一定基础 | [进阶版](examples/demo-2026-09-23-intermediate.md) |
| Veteran | 熟悉市场 | [专业版](examples/demo-2026-09-23-veteran.md) |

## 本地复现（无 API Key、无需网络）

```bash
python scripts/make_demo.py
python scripts/radar.py --fixture examples/synthetic-input.json --as-of 2026-09-23 --mode beginner --output-dir examples
python scripts/radar.py --fixture examples/synthetic-input.json --as-of 2026-09-23 --mode intermediate --output-dir examples
python scripts/radar.py --fixture examples/synthetic-input.json --as-of 2026-09-23 --mode veteran --output-dir examples
python -m unittest discover -s tests -v
```

本次公开版在离线环境验证 15 项单元测试全数通过、三种演示报告成功生成。示例输入由脚本自行生成，不需要下载真实数据。

## 数据授权与使用范围

公开仓库仅展示代码、方法、公式、公开源链接和模拟数据。不包含私有工作流、API 密钥、真实报告、真实缓存或原仓库的 Git 历史。

FRED 提供不同数据源的数据，第三方数据的使用与再分发受各自条款约束。特别是 ICE BofA 系列，公开分发受到书面批准要求限制，参见 [FRED 系列授权说明](https://fred.stlouisfed.org/series/BAMLH0A0HYM2#notes)。如独立配置实时数据，请确认使用权限并将结果存放在符合条款的非公开位置，不要将其提交至此仓库。

**教育与研究项目，不构成投资建议。**
