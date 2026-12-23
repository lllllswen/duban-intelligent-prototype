# 国家管网督办智能化双场景 OA 嵌入式原型

当前版本为 **v0.4.0**，包含两个独立智能体。每个场景只保留一个稳定 HTML 文件，历史版本通过 Git 提交记录和标签追溯。

## 在线入口

GitHub Pages 发布地址：<https://lllllswen.github.io/duban-intelligent-prototype/>

仓库保持私有时，Pages 是否允许公开访问取决于 GitHub 账号方案和仓库设置。若 Pages 不可用，请使用仓库内的 HTML 文件链接进行授权范围内预览。

## 场景

- `会议纪要智能拆解.html`：会议纪要解析、督办事项拆分、编辑、删除、恢复及对话调整
- `督办反馈智能审查.html`：督办反馈审查、关联历史反馈、附件证据核验及审查结论

## 版本与自动更新

- 版本规则见 [`VERSION.md`](VERSION.md)
- 变更记录见 [`CHANGELOG.md`](CHANGELOG.md)
- 每次推送到 `main` 会触发 `.github/workflows/pages.yml`
- 发布首页为 [`index.html`](index.html)
- 旧版本通过 Git 提交记录、标签和归档分支查看

当前目录只保留两个场景各自唯一的稳定 HTML 文件。
