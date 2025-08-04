# minerU API 使用说明文档

## 1 概述

### 1.1 项目简介

minerU 是一个开源的精确文档内容提取解决方案，专门用于从各种 PDF 文档中提取高质量的结构化内容。该工具基于 PDF-Extract-Kit 模型库，能够处理学术论文、教科书、考试试卷、研究报告等多种文档类型。

### 1.2 主要特性

- **多文档类型支持**: 学术论文、教科书、考试试卷、研究报告、报纸等
- **高精度内容提取**: 文本、公式、表格、图片及其标题的准确识别
- **多种输出格式**: Markdown、JSON 等机器可读格式
- **智能布局分析**: 自动识别文档结构和元素类型
- **内容过滤功能**: 可过滤页眉、页脚、脚注等无关内容
- **跨页面段落合并**: 支持跨列和跨页的段落识别

### 1.3 技术架构

minerU 采用多模块文档解析策略，包含四个主要阶段：
1. **文档预处理**: 使用 PyMuPDF 读取 PDF 文件，提取元数据
2. **文档内容解析**: 使用 PDF-Extract-Kit 进行布局分析和内容识别
3. **文档内容后处理**: 移除无效区域，根据位置信息拼接内容
4. **格式转换**: 生成用户所需的 Markdown 或 JSON 格式

## 2 环境配置

### 2.1 系统要求

- **操作系统**: Windows 10/11, macOS, Linux
- **Python 版本**: Python 3.7 或更高版本
- **内存要求**: 建议 8GB 以上
- **网络连接**: 需要访问 minerU API 服务

### 2.2 依赖安装

```bash
# 安装必要的 Python 包
pip install requests
pip install pathlib
pip install argparse
pip install logging
```

### 2.3 API 配置

在使用前，请修改 `minerU_complete_parser.py` 文件中的配置：

```python
# API 配置
API_BASE_URL = "https://your-api-server.com"  # 替换为您的 API 地址
API_TIMEOUT = 300  # API 请求超时时间（秒）

# 文件配置
DEFAULT_PDF_FILE = "your_document.pdf"  # 默认要解析的 PDF 文件
DEFAULT_OUTPUT_DIR = "output"    # 默认输出目录

# 解析配置
DEFAULT_PARSE_METHOD = "auto"    # 解析方法：auto, ocr, txt
DEFAULT_LOG_LEVEL = "INFO"       # 日志级别
```

## 3 使用方法

### 3.1 基本使用

#### 3.1.1 命令行使用

```bash
# 解析默认文件
python minerU_complete_parser.py

# 解析指定文件
python minerU_complete_parser.py -f your_document.pdf

# 使用 OCR 方法解析
python minerU_complete_parser.py -f your_document.pdf -m ocr

# 自定义输出目录
python minerU_complete_parser.py -f your_document.pdf -o my_output

# 自定义 API 地址
python minerU_complete_parser.py -f your_document.pdf --api-url https://your-api-url.com
```

#### 3.1.2 批量处理

```bash
# 批量解析多个文件
python minerU_complete_parser.py -b file1.pdf file2.pdf file3.pdf

# 批量处理并指定输出目录
python minerU_complete_parser.py -b file1.pdf file2.pdf -o batch_output
```

### 3.2 高级配置

#### 3.2.1 解析方法选择

- **auto**: 自动选择最适合的解析方法（推荐）
- **ocr**: 使用光学字符识别（适用于扫描版 PDF）
- **txt**: 直接提取文本（适用于纯文本 PDF）

#### 3.2.2 语言设置

支持的语言类型：
- `ch`: 中文（默认）
- `en`: 英文
- `korean`: 韩文
- `japan`: 日文
- `chinese_cht`: 繁体中文
- `ta`: 泰米尔语
- `te`: 泰卢固语
- `ka`: 格鲁吉亚语

#### 3.2.3 功能开关

```bash
# 禁用公式解析
python minerU_complete_parser.py -f document.pdf --no-formula

# 禁用表格解析
python minerU_complete_parser.py -f document.pdf --no-table

# 不下载图片文件
python minerU_complete_parser.py -f document.pdf --no-images

# 不保存原始响应
python minerU_complete_parser.py -f document.pdf --no-raw-save
```

### 3.3 编程接口使用

```python
from minerU_complete_parser import MinerUPDFParser

# 创建解析器实例
parser = MinerUPDFParser(
    api_base_url="https://your-api-server.com",
    timeout=300,
    enable_logging=True,
    log_level="INFO"
)

# 检查 API 连接
if parser.check_api_connection():
    # 解析单个文件
    result = parser.parse_pdf(
        pdf_file_path="document.pdf",
        parse_method="auto",
        output_dir="output",
        save_raw_response=True,
        create_summary=True,
        download_images=True
    )
    
    # 批量解析
    results = parser.batch_parse(
        pdf_files=["file1.pdf", "file2.pdf", "file3.pdf"],
        parse_method="auto",
        output_base_dir="batch_output"
    )
```

## 4 输出文件详解

### 4.1 主要输出文件

#### 4.1.1 `parsed_content.md`

**文件说明**: 解析后的 Markdown 格式内容文件

**文件大小**: 34KB（示例）

**内容特点**:
- 保持原文档的标题层级结构
- 正确识别和格式化数学公式
- 保留图片引用和标题
- 维持文档的阅读顺序
- 支持跨页面内容合并

**示例内容**:
```markdown
# MinerU: An Open-Source Solution for Precise Document Content Extraction

# Abstract

Document content analysis has been a crucial research area in computer vision...

# 1 Introduction

The release of ChatGPT [23; 24] at the end of 2022 ignites a wave of interest...

![](images/figure1.jpg)
Figure 1: Overview of the MinerU framework processing workflow.
```

#### 4.1.2 `content_list.json`

**文件说明**: 结构化内容列表，包含所有提取内容的详细信息

**文件大小**: 40KB（示例）

**数据结构**:
```json
[
  {
    "type": "text",
    "text": "文档标题",
    "text_level": 1,
    "page_idx": 0
  },
  {
    "type": "image",
    "page_idx": 1,
    "img_path": "images/figure1.jpg",
    "img_caption": "图片标题"
  },
  {
    "type": "text",
    "text": "正文内容",
    "page_idx": 0
  }
]
```

**字段说明**:
- `type`: 内容类型（text, image, table, formula）
- `text`: 文本内容
- `text_level`: 标题级别（1-6）
- `page_idx`: 页码索引
- `img_path`: 图片文件路径
- `img_caption`: 图片标题

#### 4.1.3 `layout_info.json`

**文件说明**: 详细的布局信息，包含每个页面元素的精确位置和类型

**文件大小**: 73KB（示例）

**包含信息**:
- 页面尺寸和布局边界框
- 每个文本块的位置坐标
- 图片、表格、公式的精确位置
- 布局标签和子布局信息
- 丢弃块信息（页眉、页脚等）

#### 4.1.4 `parse_info.json`

**文件说明**: 完整的解析信息，包含所有预处理块和段落信息

**文件大小**: 863KB（示例）

**详细内容**:
- PDF 元数据信息
- 预处理块详细信息
- 文本行和跨度的精确位置
- 置信度分数
- 公式和表格的识别结果

#### 4.1.5 `raw_response.json`

**文件说明**: API 的原始响应数据，用于调试和分析

**文件大小**: 1.1MB（示例）

**用途**:
- 调试解析问题
- 分析 API 响应结构
- 验证解析结果
- 开发自定义处理逻辑

#### 4.1.6 `summary.txt`

**文件说明**: 人类可读的解析摘要报告

**文件大小**: 351KB（示例）

**包含信息**:
- 解析时间和基本信息
- 文件大小和输出目录
- 解析信息统计
- 内容类型统计
- 生成文件列表

**示例内容**:
```
============================================================
minerU PDF 解析结果摘要
============================================================
解析时间: 2025-08-04 14:49:34
源文件: minerU论文.pdf
文件大小: 4.22 MB
输出目录: test_output
------------------------------------------------------------
解析信息:
  pdf_info: [详细解析信息...]
------------------------------------------------------------
内容统计:
  总内容项数: 498
  text: 450
  image: 15
  table: 25
  formula: 8
------------------------------------------------------------
生成的文件:
  parsed_content.md
  content_list.json
  layout_info.json
  parse_info.json
  raw_response.json
  summary.txt
  original_minerU论文.pdf
============================================================
```

#### 4.1.7 `original_[filename].pdf`

**文件说明**: 原始 PDF 文件的副本

**文件大小**: 与原始文件相同（示例：4.2MB）

**用途**:
- 保存原始文件备份
- 便于对比解析结果
- 重新解析时参考

### 4.2 图片文件

#### 4.2.1 `images/` 目录

**目录说明**: 存储从 PDF 中提取的图片文件

**文件命名**: 使用哈希值命名，确保唯一性

**支持格式**: JPG, PNG 等常见图片格式

**示例文件**:
```
images/
├── 23a7de80333f24aa608647bc1071f5ebf5285fa0adc1bddc9cc32b465c67c3ad.jpg
├── a6353409369c9001e1ecdb852d93c0f016d06db4c4422975c418e0537484979c.jpg
└── ...
```

### 4.3 批量处理输出

#### 4.3.1 `batch_summary.txt`

**文件说明**: 批量处理的汇总报告

**包含信息**:
- 处理时间统计
- 成功/失败文件列表
- 成功率统计
- 错误信息汇总

## 5 错误处理

### 5.1 常见错误及解决方案

#### 5.1.1 API 连接错误

**错误现象**: `API 连接失败`

**解决方案**:
1. 检查网络连接
2. 验证 API 地址是否正确
3. 确认 API 服务是否正常运行
4. 检查防火墙设置

#### 5.1.2 文件不存在错误

**错误现象**: `PDF 文件不存在`

**解决方案**:
1. 检查文件路径是否正确
2. 确认文件是否存在于指定目录
3. 检查文件权限

#### 5.1.3 超时错误

**错误现象**: `请求超时`

**解决方案**:
1. 增加超时时间设置
2. 检查网络连接稳定性
3. 考虑文件大小，大文件需要更长时间

#### 5.1.4 解析失败错误

**错误现象**: `PDF 解析失败`

**解决方案**:
1. 检查 PDF 文件是否损坏
2. 尝试使用不同的解析方法
3. 确认 PDF 是否为加密文件
4. 检查文件格式是否支持

### 5.2 日志文件

#### 5.2.1 `minerU_parser.log`

**文件说明**: 详细的运行日志

**日志级别**:
- DEBUG: 调试信息
- INFO: 一般信息
- WARNING: 警告信息
- ERROR: 错误信息

**用途**:
- 问题诊断
- 性能分析
- 运行监控

## 6 性能优化

### 6.1 解析速度优化

1. **选择合适的解析方法**:
   - 纯文本 PDF 使用 `txt` 方法
   - 扫描版 PDF 使用 `ocr` 方法
   - 复杂文档使用 `auto` 方法

2. **网络优化**:
   - 使用稳定的网络连接
   - 选择合适的 API 服务器位置
   - 避免在网络高峰期处理大文件

3. **文件预处理**:
   - 压缩大文件
   - 移除不必要的页面
   - 优化图片质量

### 6.2 输出文件优化

1. **选择性保存**:
   - 不需要调试时禁用原始响应保存
   - 不需要图片时禁用图片下载
   - 不需要摘要时禁用摘要生成

2. **存储空间管理**:
   - 定期清理临时文件
   - 压缩输出文件
   - 使用外部存储设备

## 7 最佳实践

### 7.1 文档准备

1. **文件格式**:
   - 使用标准 PDF 格式
   - 避免加密或密码保护
   - 确保文件完整性

2. **内容质量**:
   - 使用清晰的字体
   - 保持适当的对比度
   - 避免过度压缩

### 7.2 解析策略

1. **方法选择**:
   - 学术论文：使用 `auto` 方法
   - 扫描文档：使用 `ocr` 方法
   - 纯文本文档：使用 `txt` 方法

2. **参数调优**:
   - 根据文档类型调整超时时间
   - 根据需求选择输出格式
   - 根据存储空间选择保存选项

### 7.3 结果验证

1. **内容检查**:
   - 对比原始文档和解析结果
   - 检查标题层级是否正确
   - 验证公式和表格识别

2. **格式验证**:
   - 检查 Markdown 格式是否正确
   - 验证 JSON 数据结构
   - 确认图片引用路径

## 8 常见问题解答

### 8.1 解析质量问题

**Q: 解析结果中文本顺序混乱怎么办？**
A: 这通常是由于布局识别问题导致的。建议使用 `auto` 解析方法，或者检查原始文档的布局是否过于复杂。

**Q: 数学公式识别不准确怎么办？**
A: 确保启用了公式解析功能，对于复杂的数学公式，可能需要手动检查和修正。

**Q: 图片标题丢失怎么办？**
A: 检查图片是否在文档中有明确的标题，某些情况下可能需要手动添加标题信息。

### 8.2 性能问题

**Q: 解析速度很慢怎么办？**
A: 可以尝试以下方法：
- 使用更快的网络连接
- 选择更合适的解析方法
- 减少文件大小
- 增加超时时间

**Q: 内存使用过高怎么办？**
A: 建议：
- 关闭不必要的输出选项
- 分批处理大文件
- 增加系统内存
- 使用 SSD 存储

### 8.3 输出格式问题

**Q: 如何自定义输出格式？**
A: 目前支持 Markdown 和 JSON 格式，如需其他格式，可以基于 JSON 输出进行转换。

**Q: 如何提取特定类型的内容？**
A: 可以通过分析 `content_list.json` 文件，根据 `type` 字段筛选特定类型的内容。

## 9 技术支持

### 9.1 获取帮助

1. **官方文档**: 访问 [MinerU GitHub 仓库](https://github.com/opendatalab/MinerU)
2. **问题反馈**: 通过 GitHub Issues 提交问题
3. **社区讨论**: 参与相关技术社区讨论

### 9.2 版本更新

定期检查并更新到最新版本，以获得：
- 更好的解析性能
- 更多的文档类型支持
- 更稳定的 API 服务
- 更多的功能特性

---

**文档版本**: 1.0.0  
**最后更新**: 2025-08-04  
**维护者**: AI Assistant 