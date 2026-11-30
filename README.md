# Lab4 文档站点

使用 Python 3.12。在项目根目录安装依赖并构建：

```bash
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

打开 `http://127.0.0.1:8000/` 预览。发布时在仓库的 **Settings → Pages** 中将 **Source** 设为 **GitHub Actions**。推送文档或配置到 `main` 后，工作流将 `site/` 打包为 Pages 制品并部署。首次启用 Pages 后也可在 Actions 页面手动触发。
