# fishfocus-ci

小鱼专注（FishFocus）的 iOS 编译壳。

- 这里只有 `.github/workflows/ios-build.yml`，没有源码、没有任何密钥值。
- 源码在私有仓库里，workflow 通过仓库 Secret（服务端加密保存）里的只读 deploy key 拉取。
- 每次 push 或手动运行，都会在免费 macOS runner 上编译出未签名 `FishFocus-unsigned.ipa`，产物在该次 Actions 运行的 Artifacts 里。
- 未签名 ipa 用 Sideloadly / AltStore 自签安装到 iPhone。

Secret 需要的两个变量（在 Settings → Secrets and variables → Actions 里配置，不写进任何文件）：

| 名称 | 内容 |
| --- | --- |
| `SRC_REPO` | 私有源码仓库，格式 `用户名/仓库名` |
| `SRC_SSH_KEY` | 私有仓库的只读 deploy key 私钥（整段） |
