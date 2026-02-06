# Analysis-log 专属 SKILL

## 概述
这是一个专属于Analysis-log文件夹的SKILL技能配置文件，用于定义和管理分析日志相关的技能和工具。

## 技能配置

### 1. 日志分析技能
- **名称**: log-analyzer
- **功能**: 分析系统日志、应用日志和错误日志
- **支持格式**: .log, .txt, .json, .xml
- **主要操作**:
  - 日志解析和结构化
  - 错误模式识别
  - 时间序列分析
  - 异常检测

### 2. 数据分析技能
- **名称**: data-analyzer
- **功能**: 对分析数据进行统计和可视化
- **支持格式**: .csv, .xlsx, .json
- **主要操作**:
  - 数据清洗和预处理
  - 统计分析
  - 趋势分析
  - 数据可视化

### 3. 报告生成技能
- **名称**: report-generator
- **功能**: 生成分析报告和摘要
- **输出格式**: .md, .pdf, .html
- **主要操作**:
  - 自动生成报告模板
  - 关键指标提取
  - 可视化图表嵌入
  - 结果摘要生成

## 使用示例

### 日志分析
```bash
# 分析应用日志
analyze logs --input app.log --format json

# 错误模式识别
analyze errors --input error.log --pattern "ERROR|FATAL"
```

### 数据分析
```bash
# 统计分析
analyze data --input data.csv --stats

# 趋势分析
analyze trends --input metrics.json --time-range 7d
```

### 报告生成
```bash
# 生成分析报告
report generate --input analysis.json --output report.md

# 生成可视化报告
report visualize --input data.csv --format html
```

## 配置文件

### config.json
```json
{
  "analysis_log": {
    "enabled": true,
    "log_level": "info",
    "output_dir": "./output",
    "retention_days": 30,
    "auto_backup": true
  },
  "skills": {
    "log_analyzer": {
      "enabled": true,
      "max_file_size": "100MB",
      "supported_formats": [".log", ".txt", ".json", ".xml"]
    },
    "data_analyzer": {
      "enabled": true,
      "max_rows": 1000000,
      "supported_formats": [".csv", ".xlsx", ".json"]
    },
    "report_generator": {
      "enabled": true,
      "template_dir": "./templates",
      "output_formats": [".md", ".pdf", ".html"]
    }
  }
}
```

## 目录结构
```
Analysis-log/
├── SKILL.md          # 本文件
├── config.json       # 配置文件
├── templates/        # 报告模板
├── output/           # 分析结果输出
├── logs/             # 日志文件存储
└── data/             # 数据文件存储
```

## 更新日志

### v1.0.0 (2026-02-06)
- 初始版本发布
- 包含基础日志分析技能
- 支持数据统计分析
- 提供报告生成功能