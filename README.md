# magpie-releases

自用 magpie 的二进制发布处。源码仓库保持私有，只有这里的产物是公开的。

更新器（magpie 自带）从这里读最新版本与文件：

```
internal/update/fallback.go   releaseRepo = "BIGOSTK/magpie-releases"
```

每个版本由私有仓库的 CI 在推送 `v*` 标签时构建并发布，资产：

```
magpie-cli-linux-amd64
magpie-cli-linux-arm64
magpie-cli-darwin-amd64
magpie-cli-darwin-arm64
magpie-cli-windows-amd64.exe
magpie-cli-windows-arm64.exe
SHA256SUMS
```

产物没有 ed25519 签名，也没有 GitHub 构建证明：自建版本没有上游私钥。
magpie 的 `customReleases` 开关据此跳过这两项校验，文件仍按 SHA256SUMS 校验哈希。

本仓库的提交只用于让 GitHub 允许创建 Release，没有源码。
