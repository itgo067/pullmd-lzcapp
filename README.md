# pullmd-lzcapp

PullMD 的**懒猫微服打包仓**。只放打包相关文件，源码与移植补丁在 fork 里：

- 源码 fork：https://github.com/itgo067/pullmd （分支 `lazycat`）
- 镜像：`ghcr.io/itgo067/pullmd`、`pullmd-trafilatura`、`pullmd-playwright`，由 fork CI 在推 `v*` tag 时构建

## 三个服务

| 服务 | 镜像 | 作用 |
|---|---|---|
| `pullmd` | ghcr.io/itgo067/pullmd | 主应用（Node，端口 3000） |
| `trafilatura` | ghcr.io/itgo067/pullmd-trafilatura | HTML→Markdown 提取 sidecar |
| `playwright` | ghcr.io/itgo067/pullmd-playwright | 无头浏览器渲染 sidecar |

## 工作流

```
上游 AeternaLabsHQ/pullmd 发新版
    ↓ 手动 git merge（冲突在此暴露）
itgo067/pullmd 分支 lazycat
    ↓ 打 tag vX.Y.Z → fork CI 构建三个镜像
ghcr.io/itgo067/pullmd{,-trafilatura,-playwright}:X.Y.Z
    ↓ 本仓 Action 按镜像版本源跟版
自动 bump → 打包 → 三个镜像复制到懒猫仓 → 提交审核
```

## 必需 Secret

`LZC_API_TOKEN`（开发者中心 PAT），**必须显式映射**：

```yaml
secrets:
  LZC_API_TOKEN: ${{ secrets.LZC_API_TOKEN }}
```

## 注意

- 应用信息已在商店审核通过，Action 不重复上传，故无 `application` 块。
- 三个镜像共用同一个版本号（`tag_regex: '^\d+\.\d+\.\d+$'`），fork CI 用 matrix 同时构建。
- `package.yml` 的 `unsupported_platforms` 为 ios/android（桌面尺寸界面）。
- 上游自带的 `Build and push Docker images` workflow 已在 fork 里禁用（它推 Docker Hub，需要上游凭据）。
