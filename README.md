---
license: Apache License 2.0
tags:
- 医学考试
- 医学题库
- JSON
- 医疗教育
- 选择题
- question-answering
configs:
- config_name: default
  data_files:
  - split: train
    path: metadata/exam_files_manifest.jsonl
---

# 医学考试题库 JSON 数据集

## 直接下载

- [下载完整题库 ZIP](https://github.com/lengfeng650-star/medical-exam-question-bank-json/archive/refs/heads/main.zip)
- [metadata/dataset_summary.json](https://github.com/lengfeng650-star/medical-exam-question-bank-json/raw/refs/heads/main/metadata/dataset_summary.json)
- [metadata/exam_files_manifest.jsonl](https://github.com/lengfeng650-star/medical-exam-question-bank-json/raw/refs/heads/main/metadata/exam_files_manifest.jsonl)
- [metadata/subjects_summary.jsonl](https://github.com/lengfeng650-star/medical-exam-question-bank-json/raw/refs/heads/main/metadata/subjects_summary.jsonl)

本数据集整理自医学考试题库资料，面向医学教育、考试题库检索、医疗问答训练、题目解析生成、知识点覆盖分析等场景开放。数据以 JSON 文件为主，每个文件通常包含试卷或章节标题、题目列表、选项、答案和解析。

如需更完整的医学考试、药品说明书、中医古籍、电子病历等医疗数据合作，可发送邮件至 zhouhaoran@shujuyoupu.com。

## 数据组成

- JSON 文件数：7902
- 归一化学科数：346
- 题目总量：39307
- 有效 JSON 文件数：7902
- 原始目录数：462

公开目录按学科归一化命名，去除了原始目录中的考试类型、职称、级别、用途等信息。例如：

```text
卫生副高级_耳鼻喉（头颈外科）（副高） -> 耳鼻喉（头颈外科）
住院医师规培结业考核_【100】内科（规培结业） -> 内科
卫生专业技术初级（士）_【101】药学（士） -> 药学
```

## 目录结构

```text
data/
  subjects/
    内科/
      *.json
    耳鼻喉（头颈外科）/
      *.json
    ...
metadata/
  dataset_summary.json
  exam_files_manifest.jsonl
  subjects_summary.jsonl
README.md
```

`data/subjects/` 下存放全量公开 JSON 文件；`metadata/exam_files_manifest.jsonl` 是文件级清单，可用于检索、抽样、审计和批量加载；`metadata/subjects_summary.jsonl` 是学科级统计。

## JSON 字段说明

单个题库 JSON 文件常见结构如下：

```json
{
  "id": "题库或章节编号",
  "title": "试卷、章节或题组标题",
  "total": 5,
  "chapter_total": 120,
  "actual_total": 5,
  "questions": [
    {
      "index": 1,
      "title": "题干",
      "options": ["A. 选项A", "B. 选项B"],
      "answer": "A",
      "analysis": "答案解析"
    }
  ]
}
```

不同来源文件可能存在字段数量差异，建议使用 manifest 中的 `json_valid`、`question_count`、`title`、`public_file_path` 等字段先做过滤和索引。

## 学科分布示例

| 学科 | 文件数 | 题目数 |
|---|---:|---:|
| 护理学 | 359 | 1790 |
| 外科护理 | 201 | 997 |
| 中药学 | 151 | 755 |
| 妇产科护理 | 130 | 635 |
| 放射医学技术 | 111 | 555 |
| 麻醉学 | 110 | 549 |
| 药学 | 105 | 525 |
| 妇产科 | 98 | 490 |
| 眼科学 | 96 | 480 |
| 临床医师 | 93 | 465 |
| 口腔医师 | 93 | 465 |
| 公卫医师 | 92 | 460 |

## 加载示例

```python
from modelscope.msdatasets import MsDataset

manifest = MsDataset.load(
    "medical-exam-question-bank-json",
    namespace="SHPDataGR",
    split="train",
)

for row in manifest:
    print(row["subject"], row["public_file_path"], row["question_count"])
```

也可以直接下载仓库后按目录遍历 `data/subjects/` 中的 JSON 文件。

## 适用场景

- 医学考试题库检索与知识库建设
- 医疗教育问答、解析生成、错题分析
- 大模型医学选择题训练、评测与指令微调
- 学科覆盖、题型结构、答案解析质量分析
- 医疗数据产品演示与样例验证

## 使用说明

本数据集适用于医学教育、算法研究和数据产品评估，不构成诊疗建议，也不应用作临床决策依据。使用时请结合业务场景进行质量复核，并遵守平台协议和相关法律法规。

## 商务合作

如需更大规模医学考试题库、结构化药品说明书、医疗文献、中医药古籍、脱敏病例等数据资源，欢迎联系：

- 邮箱：zhouhaoran@shujuyoupu.com
