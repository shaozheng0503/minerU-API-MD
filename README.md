# minerU API 使用指南

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/shaozheng0503/minerU-API.svg)](https://github.com/shaozheng0503/minerU-API/stargazers)

## 📖 项目简介

minerU 是一个功能强大的 PDF 解析工具集，提供多种方式将 PDF 文件转换为 JSON 和 Markdown 格式。本项目包含完整的 API 使用示例、详细的使用文档，以及实际测试案例。

## ✨ 功能特性

### PDF 解析功能

* ✅ **多种解析模式**：支持 auto（自动）、ocr（光学字符识别）、txt（文本提取）三种解析方法
* ✅ **多格式输出**：生成 JSON、Markdown、图片等多种格式文件
* ✅ **批量处理**：支持批量处理多个 PDF 文件
* ✅ **详细日志**：提供详细的处理日志和进度信息
* ✅ **错误处理**：完善的异常处理和重试机制
* ✅ **高精度识别**：准确识别文本、公式、表格、图片及其标题

### 技术特点

* 🚀 **智能布局分析**：自动识别文档结构和元素类型
* 🔍 **内容过滤功能**：可过滤页眉、页脚、脚注等无关内容
* 📄 **跨页面段落合并**：支持跨列和跨页的段落识别
* 🎯 **多文档类型支持**：学术论文、教科书、考试试卷、研究报告等

## 📁 项目结构

```
minerU-API/
├── README.md                          # 项目说明文档
├── minerU_API_使用说明.md             # 详细的 API 使用文档
├── minerU_complete_parser.py          # 完整的 PDF 解析器
├── test_image_display.py              # 图片显示测试工具
├── 官方github示例.py                  # 官方示例代码
├── minerU论文.pdf                     # 测试用 PDF 文件
├── test_output/                       # 测试输出目录
│   ├── parsed_content.md              # 解析后的 Markdown 内容
│   ├── content_list.json              # 结构化内容列表
│   ├── layout_info.json               # 布局信息
│   ├── parse_info.json                # 解析信息
│   ├── raw_response.json              # 原始 API 响应
│   ├── summary.txt                    # 摘要报告
│   └── images/                        # 提取的图片文件
├── requirements.txt                   # Python 依赖包
├── LICENSE                           # 开源许可证
└── .gitignore                        # Git 忽略文件
```

## 🛠️ 安装依赖

### Python 依赖包

```bash
# 使用 pip 安装
pip install -r requirements.txt

# 或手动安装
pip install requests pathlib argparse logging

# 如果网络较慢，可使用国内镜像
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple requests pathlib argparse logging
```

### 系统要求

* Python 3.7+
* Windows/Linux/macOS
* 稳定的网络连接（用于 API 调用）
* 建议 8GB 以上内存

## 🚀 快速开始

### 1. 基础使用

```python
from minerU_complete_parser import MinerUPDFParser

# 创建解析器实例
parser = MinerUPDFParser()

# 解析单个 PDF 文件
result = parser.parse_pdf(
    pdf_file_path="minerU论文.pdf",
    parse_method="auto",
    output_dir="./output"
)

if result:
    print("✅ PDF 解析成功！")
else:
    print("❌ PDF 解析失败！")
```

### 2. 命令行使用

```bash
# 解析默认文件
python minerU_complete_parser.py

# 解析指定文件
python minerU_complete_parser.py -f your_document.pdf

# 使用 OCR 方法解析
python minerU_complete_parser.py -f your_document.pdf -m ocr

# 自定义输出目录
python minerU_complete_parser.py -f your_document.pdf -o my_output

# 批量处理
python minerU_complete_parser.py -b file1.pdf file2.pdf file3.pdf
```

### 3. 高级配置

```python
# 创建自定义配置的解析器
parser = MinerUPDFParser(
    api_base_url="https://your-api-server.com",
    timeout=300,
    enable_logging=True,
    log_level="INFO"
)

# 检查 API 连接
if parser.check_api_connection():
    # 解析文件
    result = parser.parse_pdf(
        pdf_file_path="document.pdf",
        parse_method="auto",
        output_dir="output",
        save_raw_response=True,
        create_summary=True,
        download_images=True
    )
```

## 📊 输出文件说明

解析完成后，会在输出目录生成以下文件：

### 主要输出文件

| 文件名 | 说明 | 大小示例 |
|--------|------|----------|
| `parsed_content.md` | Markdown 格式的解析内容 | 34KB |
| `content_list.json` | 结构化内容列表 | 40KB |
| `layout_info.json` | 详细布局信息 | 73KB |
| `parse_info.json` | 完整解析信息 | 863KB |
| `raw_response.json` | API 原始响应 | 1.1MB |
| `summary.txt` | 人类可读摘要报告 | 351KB |
| `original_[filename].pdf` | 原始 PDF 副本 | 4.2MB |

### 图片文件

```
images/
├── 23a7de80333f24aa608647bc1071f5ebf5285fa0adc1bddc9cc32b465c67c3ad.jpg
├── a6353409369c9001e1ecdb852d93c0f016d06db4c4422975c418e0537484979c.jpg
└── ...
```

## 🔧 解析方法选择指南

| 解析方法 | 适用场景 | 优点 | 缺点 |
|----------|----------|------|------|
| `auto` | **通用推荐** | 自动选择最佳方法，准确度高 | 处理时间稍长 |
| `txt` | 纯文本 PDF | 速度快，适合文字密集文档 | 不能处理图片和表格 |
| `ocr` | 扫描版 PDF | 能处理图片化的文档 | 处理时间长，对图片质量要求高 |

## 📖 详细文档

* 📖 [minerU API 使用说明文档](minerU_API_使用说明.md) - 详细的 API 接口说明和 Python 示例
* 🔧 支持的解析方法：`auto`（推荐）、`ocr`、`txt`
* 📊 输出格式：JSON、Markdown、图片文件

## ⚙️ 配置说明

### API 服务地址配置

在使用前，请修改 `minerU_complete_parser.py` 文件中的配置：

```python
# API 配置
API_BASE_URL = "https://your-api-server.com"  # 替换为您的 API 地址
API_TIMEOUT = 300  # API 请求超时时间（秒）

# 文件配置
DEFAULT_PDF_FILE = "your_document.pdf"  # 默认要解析的 PDF 文件
DEFAULT_OUTPUT_DIR = "output"    # 默认输出目录
```

## 📖 使用示例

### 示例1：基础 PDF 解析

```python
import os
from minerU_complete_parser import MinerUPDFParser

# 检查文件存在
pdf_file = "minerU论文.pdf"
if os.path.exists(pdf_file):
    parser = MinerUPDFParser()
    result = parser.parse_pdf(
        pdf_file_path=pdf_file,
        parse_method="auto",
        output_dir="./output"
    )
    print(f"解析结果: {result}")
```

### 示例2：批量处理

```python
from minerU_complete_parser import MinerUPDFParser

parser = MinerUPDFParser()

# 批量处理多个文件
results = parser.batch_parse(
    pdf_files=["file1.pdf", "file2.pdf", "file3.pdf"],
    parse_method="auto",
    output_base_dir="./batch_output"
)

print(f"处理统计: 成功{len([r for r in results if r['status'] == 'success'])}, "
      f"失败{len([r for r in results if r['status'] == 'error'])}, "
      f"总计{len(results)}")
```

### 示例3：不同解析方法对比

```python
methods = ["auto", "ocr", "txt"]
pdf_file = "document.pdf"
parser = MinerUPDFParser()

for method in methods:
    print(f"\n使用 {method} 方法解析...")
    result = parser.parse_pdf(
        pdf_file_path=pdf_file,
        parse_method=method,
        output_dir=f"./output_{method}"
    )
    print(f"{method} 方法结果: {'成功' if result else '失败'}")
```

## ⚠️ 注意事项

1. **网络连接**：确保网络连接稳定，API 调用需要网络访问
2. **文件大小**：大文件（>50MB）处理时间较长，建议使用 `ocr` 方法
3. **超时设置**：默认超时为 5 分钟，大文件可能需要更长时间
4. **错误处理**：程序包含完善的错误处理，查看日志了解具体错误信息

## 🐛 常见问题

### Q1: "Module not found" 错误

```bash
# 解决方案：安装依赖包
pip install requests pathlib argparse logging
```

### Q2: API 连接失败

```bash
# 检查网络连接和 API 地址
# 确认 API 服务是否在线
curl https://your-api-server.com/docs
```

### Q3: PDF 解析失败

```python
# 尝试不同的解析方法
methods = ["auto", "txt", "ocr"]
for method in methods:
    try:
        result = parser.parse_pdf(pdf_path, parse_method=method)
        if result:
            break
    except Exception as e:
        print(f"{method} 方法失败: {e}")
```

### Q4: 输出文件为空

* 检查 PDF 文件是否损坏
* 尝试使用 `ocr` 方法处理扫描版 PDF
* 查看详细日志了解具体错误

## 🔄 更新日志

### v2.0.0 (2025-08-04)

* ✅ 完全重写 API 使用说明文档
* ✅ 添加详细的输出文件说明
* ✅ 完善错误处理和日志记录
* ✅ 增加批量处理功能
* ✅ 提供完整的测试案例
* ✅ 优化代码结构和注释

### v1.0.0 (2024-01)

* ✅ 初始版本发布
* ✅ 支持基础 PDF 解析功能
* ✅ 添加批量处理功能
* ✅ 完善错误处理机制

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📞 联系方式

* 项目地址：https://github.com/shaozheng0503/minerU-API
* 问题反馈：通过 GitHub Issues 提交问题
* 官方文档：https://github.com/opendatalab/MinerU

## 🙏 致谢

* 感谢 [minerU](https://github.com/opendatalab/MinerU) 项目提供的 PDF 解析能力
* 感谢所有贡献者的支持
* 感谢开源社区的力量

---

**⭐ 如果这个项目对你有帮助，请给个 Star 支持一下！**

## About

minerU 是一个功能强大的 PDF 解析工具集，提供多种方式将 PDF 文件转换为 JSON 和 Markdown 格式。本项目包含完整的 API 使用示例、详细的使用文档，以及实际测试案例。

### Resources

* [minerU 官方仓库](https://github.com/opendatalab/MinerU)
* [PDF-Extract-Kit](https://github.com/opendatalab/PDF-Extract-Kit)
* [详细使用文档](minerU_API_使用说明.md)

### License

MIT license 