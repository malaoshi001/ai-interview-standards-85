<div align="center">

![岗位 AI 面试标准库](docs/images/banner.png)

# 岗位 AI 面试标准库

64 个岗位的 AI 面试标准，每个岗位一份 Excel。明确该岗位面试要考察什么、怎么问、怎么判、什么算合格——把资深 HR 的判断力变成可复用、可交接的结构化标准。

[![License: MIT](https://img.shields.io/badge/license-MIT-red.svg)](LICENSE)
[![Positions](https://img.shields.io/badge/positions-64-orange.svg)]()
[![Format](https://img.shields.io/badge/format-xlsx-green.svg)]()

</div>

## 简介

面试最大的问题不是"问什么"，而是"同一个岗位，十个人面出十套标准"。本仓库把每个岗位的能力项、行为化问题、评分锚点与录用阈值固定下来，让面试可对照、可追溯、可交接。

64 份标准覆盖管理层到基层的完整岗位谱系，采用统一模板，便于横向对比与批量使用。

## 特性

- **覆盖完整** —— 64 个岗位，涵盖管理层、专家、高级、中级、初级五个层级
- **统一模板** —— 每份标准结构一致，便于横向对比
- **行为化问题** —— 面试问题按 STAR 结构编写，指向可观察行为
- **评分锚点** —— 明确各分数的判定标准，减少主观偏差
- **红旗信号** —— 标注需要警惕的作答模式
- **可配套使用** —— 与面试评分技能联动，自动评逐字稿

## 内容概览

| 职能 | 代表岗位 |
|---|---|
| 管理层 | CEO / 总经理、HRD、财务总监、CTO、产品总监、销售副总裁 |
| 人力资源 | HRBP、招聘专员、薪酬绩效、培训专员 |
| 财务法务 | 会计、出纳、经营分析、法务专员 |
| 产品运营 | 产品经理（初/中/高）、产品运营、用户运营、内容运营 |
| 技术研发 | 架构师、后端 / 前端 / 移动端、算法、大数据、测试、DevOps、安全 |
| 市场销售 | 销售总监、大客户、市场品牌 |
| 职能支持 | 行政专员、采购、客服 |

完整清单见 [`standards/`](standards/) 目录。

## 每份标准包含

- 岗位定位与核心价值
- 关键能力项及权重
- 行为化面试问题（STAR 结构）
- 评分锚点与判定标准
- 红旗信号
- 录用建议阈值

## 快速开始

```bash
git clone https://github.com/malaoshi001/ai-interview-standards-85.git
cd ai-interview-standards-85/standards
```

按岗位找到对应 Excel：

1. 面试前读一遍能力项与问题清单
2. 面试中对照行为指标记录证据
3. 面试后按评分锚点给出结论

需要自动评估面试逐字稿时，配合 [interview-competency-scoring](https://github.com/malaoshi001/interview-competency-scoring) 技能使用。

## 目录结构

```
ai-interview-standards-85/
├── README.md
├── standards/                      # 64 份岗位标准
│   ├── 01-CEO-总经理-管理层-AI面试标准.xlsx
│   ├── 02-战略与商业分析师-高级-AI面试标准.xlsx
│   ├── 03-法务专员-中级-AI面试标准.xlsx
│   └── ...
└── docs/images/
```

文件名格式：`序号-岗位名-职级-AI面试标准.xlsx`

## 职级覆盖

| 职级 | 示例 |
|---|---|
| 管理层 | CEO、HRD、CTO、财务总监 |
| 专家 / 资深 | 架构师、战略分析师 |
| 高级 | 产品经理、后端工程师、HRBP |
| 中级 | 会计、招聘专员、UI 设计师 |
| 初级 | 出纳、培训专员、前端工程师 |

## 相关项目

| 项目 | 说明 |
|---|---|
| [interview-competency-scoring](https://github.com/malaoshi001/interview-competency-scoring) | 面试能力项识别与评分技能，与本标准库配套 |
| [mk-expert-packs](https://github.com/malaoshi001/mk-expert-packs) | 4 个 AI 专家包 |
| [ai-enablement-playbook](https://github.com/malaoshi001/ai-enablement-playbook) | 12 部门 AI 落地案例库 |

## 作者

马康 —— 16 年 HR / 组织专家。个人站：[makang.vip](https://makang.vip)

## License

[MIT](LICENSE) —— 可自由使用、修改与分发。

## 贡献

欢迎通过 Issue 反馈岗位标准缺口或内容问题，或通过 Pull Request 补充新岗位。
