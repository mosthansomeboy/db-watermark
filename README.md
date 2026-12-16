# 数据库水印 · 分组水印与所有权追踪

《大数据分析与安全》实验二：在关系型数据上嵌入分组水印，并测试它在三类攻击下的检出率，用于数据泄露后的所有权举证。

## 做了什么

1. **分组嵌入**：按主键哈希把元组分到若干组，每组用组内属性值的统计特征承载水印位，避免逐行改动单条记录。
2. **检测**：按同一哈希规则重构分组，比对承载位与原始水印的匹配度，得到检出分数。
3. **攻击测试**：逐档加码施加三类攻击，观察检出分数随攻击强度的变化
   - 子集删除（按比例删除元组）
   - 属性重排（打乱列/行顺序而不改值）
   - 插入稀释（掺入无关记录稀释水印比例）
4. **效用对比**：对嵌入水印前后的数据做分类任务对比，确认水印对可用性的影响。

阈值取 T = 0.75。结论：属性重排几乎不掉分，子集删除在中低强度下仍可检出，插入稀释是唯一跌破阈值的攻击——这也是报告里给出的水印强度上限。

## 目录

```
实验代码与结果/
├── watermark.py          # 水印嵌入与检测
├── extra_stats.py        # 攻击强度档位与统计
├── prepare_data.py       # 数据清洗（UCI Adult）
├── build_report.py       # 曲线与表格生成
├── results.json          # 各攻击强度下的检出分数
├── robustness.png        # 鲁棒性曲线
├── utility_compare.png   # 效用对比
└── 数据集_UCI/           # Adult 数据集
实验2_数据库水印与所有权追踪_实验报告.pdf
```

## 运行

```bash
pip install pandas numpy matplotlib scikit-learn
python prepare_data.py       # 生成 adult.csv
python watermark.py          # 嵌入 + 检测
python extra_stats.py        # 攻击档位统计
python build_report.py       # 输出图表
```

## 数据来源

UCI Machine Learning Repository — Adult（Census Income）数据集，公开可用。

> 仅用于课程实验与学术复现，不涉及任何真实个人信息。
