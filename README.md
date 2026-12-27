# 真金AI早报 · RealCash AI

面向非技术商业创始人的每日 AI 商业验证简报，托管于 GitHub Pages：

- 在线访问：<https://hhhtms-cmd.github.io/realcash-ai/>
- 数据目录：`data/issues/YYYY-MM-DD.json`
- 索引文件：`data/index.json`

## 每日更新方式

将新一期 `YYYY-MM-DD.json` 放入 `data/issues/` 目录后，运行以下命令更新索引并提交：

```bash
python3 scripts/add_issue.py
```

网页会自动读取 `data/index.json` 并默认展示最新一期，右上角可切换往期。
