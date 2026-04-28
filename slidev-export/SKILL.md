---
name: slidev-export
description: 用中文指导用户把 Slidev 导出为 PDF、PPTX、PNG 等格式，并处理点击动画展开、字体缺失和导出稳定性。适用于“我要导出 PDF”“我要做讲义版”“我要生成图片或 PPTX 交付”等请求。
---

# Slidev 导出

导出前先保证页面本身在浏览器中稳定渲染，再讨论格式。

## 何时使用本技能

- 需要 PDF、PPTX、PNG、Markdown 导出。
- 需要讲义版或归档版材料。
- 需要解决字体、点击动画、资源加载问题。

## 导出方式

- 浏览器导出：适合快速确认。
- CLI 导出：适合可重复交付和脚本化流程。

## 导出格式

- PDF：最稳的正式交付格式。
- PPTX：给他人继续改稿时使用。
- PNG：做海报图、长图或单页分享。
- Markdown：保留结构化产物。

## CLI 选项

常用命令：

```bash
npx slidev export
npx slidev export --format pptx
npx slidev export --format png
npx slidev export --with-clicks
```

## 高级选项

常用增强项：

- `--output`
- `--range`
- `--timeout`
- `--wait`
- `--dark`

复杂页面或资源多时，再增加等待和超时。

## Frontmatter 配置

可在 frontmatter 中设置：

- `exportFilename`
- `download`

让导出名和下载行为与项目保持一致。

## 点击动画处理

若需要讲义版或让读者看到每一步展开内容，优先使用 `--with-clicks`。

## 导出质量

当页面含中文、图表或复杂截图时，优先检查：

- 字体是否正确。
- 图片是否清晰。
- 深浅模式是否一致。

## package.json 脚本

推荐把常用导出写入脚本：

```json
{
  "scripts": {
    "export": "slidev export",
    "export:pdf": "slidev export --format pdf",
    "export:pptx": "slidev export --format pptx",
    "export:png": "slidev export --format png"
  }
}
```

## 导出问题处理

常见问题：

- 中文字体缺失。
- 图片未加载。
- 动画状态不符合预期。
- 导出超时。

先修页面与资源，再重试命令。

## 导出与构建的区别

- `export`：生成静态文件给阅读者。
- `build`：生成可部署站点。

如果用户只要交付 PDF，不要误导到部署流程。

## 最佳实践

- 尽早试导出，不要等到交付前最后一刻。
- 中文项目优先检查字体。
- 需要发给别人继续编辑时再考虑 PPTX。
- 需要归档和正式查看时优先 PDF。

## 导出工作流

推荐顺序：

- 本地预览。
- 修正字体和资源。
- 选择格式。
- 执行导出。
- 抽样检查结果。

## 输出格式

输出时优先给：

- 最终导出命令。
- 所选格式及理由。
- 是否需要 `--with-clicks`、`--wait`、`--timeout`。
