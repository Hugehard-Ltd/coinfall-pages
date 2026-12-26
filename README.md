# COINFALL · GitHub Pages

**在线试玩：** <https://hugehard-ltd.github.io/coinfall-pages/>

这个公开仓库专门托管 COINFALL: Pocket Arcade 的 GitHub Pages 静态产物。源码与测试在 `Hugehard-Ltd/COINFALL` 仓库维护；这里仅提交生产构建，不在 Pages 仓库里直接改游戏代码。

## 本版内容

- 构建来源：`Hugehard-Ltd/COINFALL` 的 `d161d0c0c06494fa441b024ae7c4496749249947`。保留原三台街机，新增按公开专利与百科研究实现的「三轴工坊 / Triple Crank」与「往复铜台 / Shuttle Table」两台拟真机构机台。
- 本版满币修复：低/中画质也为往复铜台保留 160 枚工作容量（初始 134 枚，高画质上限 240）；台面往复周期由 6.4 s 调为 2.8 s，使完全满额时仍靠真实刚体落币自行释放容量。修复了旧版移动端画质降档后初始即超限或加到 140 枚后长期无币可出的自锁。
- 构建命令：`npm run build:pages`，Vite 使用**相对 base `./`**；HTML、脚本、样式、音频、预览图都相对当前页面解析，不包含写死的仓库名或域名。
- 本版共 5 张机台预览，Service Worker 预缓存 164 条（含新的两张预览）；三首交付 BGM 未改动。
- 托管方式：`main` 分支根目录由 GitHub Pages 直接发布；`.nojekyll` 关闭 Jekyll，保留原样静态文件。
- PWA：启动注册成功后显式调用 `registration.update()`，避免旧 Service Worker 缓存继续运行；Workbox 在发现新发布后激活并自动重载一次。已经运行旧缓存的浏览器这一次需要让浏览器执行一次更新检查；安装本版后的后续发布可在普通刷新/重开时更新。源码修复提交 `cc6ca0f`。
- PWA：manifest 的 `start_url`/`scope` 与 Service Worker 注册 scope 都是相对路径 `./`，在当前 Pages 下解析为 `/coinfall-pages/`；预缓存 URL 相对 worker 目录；支持安装及离线运行。
- 游戏包含纯虚拟游戏币，不含充值、真实支付或实物兑奖。真机调研来源、实现边界与可复现实验在[源码仓库的调研报告](https://github.com/Hugehard-Ltd/COINFALL/blob/main/docs/realistic-mechanics.md)；本次试玩实拍见[源码仓库 v3 录像说明](https://github.com/Hugehard-Ltd/COINFALL/blob/main/docs/playtest-videos/README.md)。

## 更新部署

在源码仓库执行 `npm run build:pages`，把新的 `dist/` 内容同步到本仓库根目录（保留 `.nojekyll` 和本说明），提交并推送到 `main` 即可触发 Pages 更新。
