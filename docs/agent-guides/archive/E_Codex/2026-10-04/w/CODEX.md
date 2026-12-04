# 分类模型作业规范

## 目标

本目录完成“分类模型的应用与比较”实验：使用 UCI Online Shoppers Purchasing Intention 公开用户行为数据，比较逻辑回归和决策树的购买意向预测性能，并形成可写入 Word 的代码、图表与结果。

## 目录约定

- `data/online_shoppers_intention.csv`：UCI 官方下载的源数据，不手工修改。
- `classification_model_comparison.py`：主实验程序；每行关键操作均有中文注释。
- `outputs/`：运行程序生成的结果；不手工篡改模型指标或图表。
- `build_word_report.py`：从真实运行结果生成 Word 实验报告。
- `Abstract.md`：本次已完成内容、数据版本与验证边界；不提交到 Git。

## 数据与实验边界

- 预测目标为 `Revenue`：1 表示该会话最终购买，0 表示未购买。
- 数据划分为 80% 训练集和 20% 测试集，并通过 `stratify` 保持购买类别比例。
- 缺失值填补、数值标准化和类别独热编码必须置于模型流水线中，且只在训练折拟合，避免测试集泄漏。
- 五折分层交叉验证和网格搜索只使用训练集；测试集只做最终评估一次。
- 类别不平衡时以训练集五折交叉验证 F1 选择参数，最终同时报告准确率、精确率、召回率与 F1。

## 验证规则

- 修改模型代码后运行 `python -B classification_model_comparison.py`。
- 检查 `outputs/` 中的模型指标、最优参数、详细分类报告、两个混淆矩阵、两张学习曲线、两张验证曲线和实验清单。
- 修改报告生成代码后运行 `python -B build_word_report.py`，并渲染检查 Word 页面。
- 不以硬编码指标、删除异常或提前对全体数据拟合预处理器的方式绕过验证。
