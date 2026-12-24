# eucli-cli-release

Eucli CLI 通道纯静态索引仓库。

- 本仓库**不再存放任何 GitHub Release 二进制成品**，仅维护 `catalog.json` 静态索引。
- 所有 CLI 工具的压缩包、可执行程序与校验清单均发布在各自所属源码仓库的 GitHub Releases，`catalog.json` 中的下载地址直接指向各源码仓库。
- 索引由通用云端发布中枢 [`eucli-projects/release-workflows`](https://github.com/eucli-projects/release-workflows) 在各 CLI 仓库手动触发发布流程时原子更新。