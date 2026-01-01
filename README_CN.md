[English](README.md) | [中文](README_CN.md)

# PDF 翻译技能

将 PDF 文档翻译成任意语言，同时保留原有的结构、布局、颜色和样式。

## 痛点

翻译 PDF 文档通常很麻烦：
- 复制粘贴会丢失所有格式
- 在线工具会破坏布局
- 专业翻译服务又贵又慢
- 技术图表和组织架构图尤其难处理

## 解决方案

这个 Claude Code 技能可以**原地翻译** PDF 文本，保留：
- ✅ 原始布局和位置
- ✅ 背景颜色（黄色框、蓝色标题等）
- ✅ 字体大小和文字颜色
- ✅ 文档结构

**翻译时间：约 1 分钟**，而手动操作需要数小时。

## 环境要求

- Python 3.8+
- pymupdf (`pip install pymupdf`)
- Claude Code CLI

## 安装

### 方式 1：Git Clone

```bash
git clone https://github.com/wshuyi/translate-pdf-skill.git
cp -r translate-pdf-skill/skills/translate-pdf ~/.claude/skills/
```

### 方式 2：插件市场

```bash
/plugin install translate-pdf@wshuyi/translate-pdf-skill
```

## 使用方法

直接告诉 Claude 你想做什么：

```
"把这个PDF翻译成中文"
"Translate this PDF to English"
"把 report.pdf 翻译成日文"
```

Claude 会：
1. 提取 PDF 中的所有文本
2. 翻译成目标语言
3. 替换文本同时保留样式
4. 输出翻译后的 PDF

## 支持的语言

| 语言 | 字体 |
|------|------|
| 英文、西班牙语、葡萄牙语、法语、德语等 | helv |
| 简体中文 | china-ss |
| 繁体中文 | china-ts |
| 日文 | japan |
| 韩文 | korea |

## 示例

**输入**：葡萄牙语组织架构图 (Suprimentos.pdf)

**命令**："把这个PDF翻译成中文"

**输出**：布局和样式完全一致的中文版本

## 工作原理

1. **提取**：解析 PDF 获取所有文本块的位置、字体和颜色
2. **翻译**：Claude 翻译每个文本字符串
3. **替换**：使用透明填充的 PDF 重绘功能删除原文本
4. **插入**：在相同位置添加翻译文本，保持样式一致

## 常见问题

**Q：支持扫描版 PDF 吗？**
A：不支持，本技能适用于文本型 PDF。扫描文档需要先进行 OCR。

**Q：会改变 PDF 布局吗？**
A：不会，布局完全保留，只有文字内容改变。

**Q：图片和图表怎么处理？**
A：图片保留不变，只翻译 PDF 中的文本。

## 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE)

## 作者

[@wshuyi](https://github.com/wshuyi)

---

🤖 由 [Claude Code](https://claude.com/claude-code) 生成
