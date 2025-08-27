# CloudComparer 部署项目

本项目用于从上游开源仓库 [CloudComparer](https://github.com/ilyas-it83/CloudComparer) 构建并部署静态站点（Jekyll）。

## 目录结构

- `upstream/CloudComparer`: 上游源码（通过 `git clone` 获取）
- `.github/workflows/pages.yml`: GitHub Pages 部署工作流
- `Dockerfile`: 多阶段构建（Ruby 构建 Jekyll，Nginx 提供静态服务）
- `docker-compose.yml`: 可选的本地运行（需要安装 Docker）

## 使用方式

### 方案 A：GitHub Pages（推荐）
1. 将本仓库推送到你自己的 GitHub 仓库。
2. 在仓库 Settings → Pages：
   - Build and deployment: 选择 GitHub Actions。
3. 合并到 `main` 或手动运行工作流，完成后页面会自动发布。

工作流会自动：
1. 检出当前仓库与上游 `CloudComparer` 源码。
2. 使用 Ruby/Jekyll 构建站点到 `_site`。
3. 发布到 GitHub Pages。

### 方案 B：Docker 本地运行（需安装 Docker）

```bash
docker compose up --build -d
# 访问 http://localhost:8080
```

> Dockerfile 为多阶段构建，会先在 Ruby 环境中构建 `_site`，再用 Nginx 提供静态文件服务。

## 上游项目

- CloudComparer: 比较各大公有云的托管服务，对应仓库见上方链接。


