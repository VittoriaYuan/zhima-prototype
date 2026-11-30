# 芝麻开花 · 网页版原型

产品原型（可交互 HTML），给开发对齐页面与流程用。

## 怎么看

- **在线预览**：https://vittoriayuan.github.io/zhima-prototype/
- **仓库地址**：https://github.com/VittoriaYuan/zhima-prototype
- 本地：用浏览器直接打开 `zhima-prototype.html`（或 `index.html`）

底部切换条可切换四个页面：

| 页面 | 说明 |
|------|------|
| 全部日记 | 列表 + 简单记录（心情流程）+ 编辑日记 + Anna 侧栏 |
| 写长日记 | 长文编辑、工具栏、分享、召唤 Anna |
| 召唤 Anna | 写作时打开 Anna 伴侣的状态 |
| 日日变更好 | 周记录 / 洞察 / 下周建议 |

## 产品文档

- [日日变更好 · 产品说明](./日日变更好-产品说明.md)（含洞察打分算法）
- [设计色组](./Jiandanxinli-Design.md)

## 给开发

- 单文件：`zhima-prototype.html`（模板 + 轻量交互逻辑）
- 视觉与文案以原型为准；交互状态机在文件末尾 `DC_PAGES` 中
- 当前为网页桌面端布局，非 App 端

## 说明

这是产品原型，不是生产代码。实现时请按技术栈重写，不要直接拷贝原型引擎。
