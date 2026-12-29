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

完整题库含 39,307 道题，按 346 个学科归档。题目包含选项、答案和解析。

[下载完整数据集 ZIP（GitHub）](https://github.com/lengfeng650-star/medical-exam-question-bank-json/archive/refs/heads/main.zip)

## 数据构成

7,902 个题库 JSON 文件，按学科存放在 `data/subjects/`。[文件索引](https://raw.githubusercontent.com/lengfeng650-star/medical-exam-question-bank-json/main/metadata/exam_files_manifest.jsonl) · [学科统计](https://raw.githubusercontent.com/lengfeng650-star/medical-exam-question-bank-json/main/metadata/subjects_summary.jsonl)

## 字段清单

| 对象 | 字段 |
| --- | --- |
| 题组 | `id`、`title`、`total`、`chapter_total`、`actual_total`、`questions` |
| 单题 | `questions[].index`、`questions[].title`、`questions[].options`、`questions[].answer`、`questions[].analysis` |
| 文件索引 | `file_id`、`subject`、`public_file_path`、`title`、`question_count`、`json_valid`、`sha256` |

## 适用场景

医学教育、题库检索、选择题作答评测和解析质量评测。

## 许可与署名

数据集许可为 Apache License 2.0。

## 联系方式

[数巨有谱官网](https://www.shujuyoupu.com/) · [bussiness@shujuyoupu.com](mailto:bussiness@shujuyoupu.com)
