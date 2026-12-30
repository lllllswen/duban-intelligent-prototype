# 国家管网督办智能化三场景 OA 嵌入式原型

当前版本为 **v0.6.2**，对应业务原型 **V2**。三个场景均使用演示数据，发送到 OA 的操作仅作模拟。每个场景只保留一个稳定 HTML 文件，历史版本通过 Git 提交记录和标签追溯。

## 在线入口

GitHub Pages 发布地址：<https://lllllswen.github.io/duban-intelligent-prototype/>

仓库保持私有时，Pages 是否允许公开访问取决于 GitHub 账号方案和仓库设置。若 Pages 不可用，请使用仓库内的 HTML 文件链接进行授权范围内预览。

## 场景

- `会议纪要智能拆解.html`：解析会议纪要，通过对话预览和确认事项修改，重新解析时逐项处理差异。
- `督办反馈智能审查.html`：分四步展示审查进度，结合历史反馈和附件证据查看风险及审查建议。
- `征询自动查重对比提示.html`：承办人在征询反馈单中查阅本部门相似任务的成果形式和办理时限，自主填写并模拟提交。

## 版本与自动更新

- 版本规则见 [`VERSION.md`](VERSION.md)
- 变更记录见 [`CHANGELOG.md`](CHANGELOG.md)
- 每次推送到 `main` 会触发 `.github/workflows/pages.yml`
- 发布首页为 [`index.html`](index.html)
- 旧版本通过 Git 提交记录、标签和归档分支查看

当前目录只保留三个场景各自唯一的稳定 HTML 文件。
