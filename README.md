# COINFALL · GitHub Pages

**在线试玩：** <https://hugehard-ltd.github.io/coinfall-pages/>

这个公开仓库专门托管 COINFALL: Pocket Arcade 的 GitHub Pages 静态产物。源码与测试在 `Hugehard-Ltd/COINFALL` 仓库维护；这里仅提交生产构建，不在 Pages 仓库里直接改游戏代码。

## 本版内容

- 构建来源：`Hugehard-Ltd/COINFALL` 的 `27d4812`（Classic 投币推力、通知分层、奖励组合徽章与试玩视频）。
- 构建命令：`npm run build:pages`，Vite 使用**相对 base `./`**；HTML、脚本、样式、音频、预览图都相对当前页面解析，不包含写死的仓库名或域名。
- 托管方式：`main` 分支根目录由 GitHub Pages 直接发布；`.nojekyll` 关闭 Jekyll，保留原样静态文件。
- PWA：manifest 的 `start_url`/`scope` 与 Service Worker 注册 scope 都是相对路径 `./`，在当前 Pages 下解析为 `/coinfall-pages/`；预缓存 URL 相对 worker 目录；支持安装及离线运行。
- 游戏包含纯虚拟游戏币，不含充值、真实支付或实物兑奖。

## 更新部署

在源码仓库执行 `npm run build:pages`，把新的 `dist/` 内容同步到本仓库根目录（保留 `.nojekyll` 和本说明），提交并推送到 `main` 即可触发 Pages 更新。
