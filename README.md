# Prompt Reader — 单文件提示词阅读器

一个零依赖、单 HTML 文件的 AI 提示词管理工具。双击 `index.html` 就能用，不用安装、不用服务器，数据只存在你自己的浏览器 localStorage 里。

## 功能

- 搜索提示词（标题 / 内容 / 分类）
- 按分类筛选
- 收藏常用提示词
- 一键复制提示词
- 新增 / 删除提示词
- 导入 / 导出 JSON（兼容 `title`+`body` 或 `name`+`prompt` 字段）

## 使用

1. 下载 `index.html`
2. 用浏览器打开
3. 开始搜索、收藏、复制；也可以点「导入 JSON」把自己的提示词库导进来

## JSON 格式

```json
[
  { "title": "电影感人像", "cat": "图片", "body": "Photorealistic cinematic portrait..." }
]
```

## License

MIT
