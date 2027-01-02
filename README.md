# Asleep Release

**Asleep（哄睡）** Android 客户端的公开版本发布、安装包归档与在线更新检查仓库。

- 开发者：`gmyboy`
- 应用包名：`com.gmyboy.asleep`
- 支持环境：Android 8.0+（API 26+），架构 `arm64-v8a`
- 最新下载：[GitHub Releases](https://github.com/gmyboy/Asleep-Release/releases/latest)
- 离线语音模型仓库：[gmyboy/Asleep-Model](https://github.com/gmyboy/Asleep-Model)

## 版本归档

| 版本 | Build | 发布日期 | 文件名 | 大小 | SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `v0.2.3` | `6` | 2027-01-02 | [`Asleep-v0.2.3-release.apk`](releases/v0.2.3/Asleep-v0.2.3-release.apk) | 67.75 MB | `086ffaf2936cd58c330f5cd0040127a0613de105d797bc0339312f5b2e9f2f97` |
| `v0.2.2` | `5` | 2026-12-29 | [`Asleep-v0.2.2-release.apk`](releases/v0.2.2/Asleep-v0.2.2-release.apk) | 67.74 MB | `a602fcc8fbf3a80a650c2a8d842a9d3a86cf739e2e18486365b9d5c77d1de06a` |
| `v0.2.1` | `4` | 2026-12-28 | [`Asleep-v0.2.1-release.apk`](releases/v0.2.1/Asleep-v0.2.1-release.apk) | 67.72 MB | `f3173dd620e73ed94e752a3d4a9a8cc5c4573b7dfdd635fb2065b04674e46f50` |
| `v0.2.0` | `3` | 2026-12-28 | [`Asleep-v0.2.0-release.apk`](releases/v0.2.0/Asleep-v0.2.0-release.apk) | 67.71 MB | `1d5fed01adbaafcff932b4cd4cac1617ddf087851d61f702aa933c04c8166b7e` |

签名证书 SHA-256：`fad2ac9d327875c1d4dc3c6722f2d2b624e976973d11f77bfc087816d70434d7`

## 自动发布机制

仓库内置 [publish-release.yml](.github/workflows/publish-release.yml) 工作流，只需向 `main` 分支提交并推送安装包，GitHub Actions 会自动打标签并发布 Release，无需手动推 tag 或网页端上传：

1. 将版本安装包放入 `releases/<tag>/Asleep-<tag>-release.apk`（附 `RELEASE_NOTES.md` 与 `SHA256SUMS.txt`）并提交到 `main`。
2. 在 GitHub Desktop 直接点击 **Push origin**（或 `git push origin main`）。
3. GitHub Actions 自动校验 SHA-256、创建对应版本标签与 GitHub Release，并将 `.apk` 与 `SHA256SUMS.txt` 发布为 Release Asset。
4. 客户端在 **设置 → 关于应用 → 检查更新** 中即可自动检测最新 Release 并下载安装。
