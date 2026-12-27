# COINFALL · GitHub Pages

**在线试玩：** <https://hugehard-ltd.github.io/coinfall-pages/>

这个公开仓库专门托管 COINFALL: Pocket Arcade 的 GitHub Pages 静态产物。源码与测试在 `Hugehard-Ltd/COINFALL` 仓库维护；这里仅提交生产构建，不在 Pages 仓库里直接改游戏代码。

## 本版内容

- 构建来源：`Hugehard-Ltd/COINFALL` 的 `645adc0b431c2cf2e554446d05d985d223ddf566`。
- 本版修复底部选择下落位置的滑条与实际落点左右相反的问题：统一屏幕位置到世界坐标的映射，让滑条、落点指示与真实落币同向，并补充五台机台的映射单测与真实触控回归。
- 完整保留原三台街机，以及按公开专利与百科研究实现的「三轴工坊 / Triple Crank」「往复铜台 / Shuttle Table」两台拟真机构机台。
- 保留满币修复：低/中画质也为往复铜台保留 160 枚工作容量（初始 134 枚，高画质上限 240）；台面往复周期为 2.8 s，使完全满额时仍可靠真实刚体落币自行释放容量。
- 构建命令：`npm run build:pages`，Vite 使用相对 base `./`；HTML、脚本、样式、音频、预览图均相对当前页面解析。
- 本版共 5 张机台预览，Service Worker 预缓存 164 条；三首交付 BGM 未改动。
- 托管方式：`main` 分支根目录由 GitHub Pages 直接发布；`.nojekyll` 关闭 Jekyll，保留原样静态文件。
- PWA：启动注册成功后显式调用 `registration.update()`，并在 Workbox 发现新发布后激活并自动重载一次。已运行旧缓存的浏览器可能仍需等到浏览器允许一次更新检查；安装本版后的后续发布通常可在普通刷新或重开时更新。清除站点数据或移除 PWA 会删除本地游戏进度，不应作为普通刷新建议。
- PWA：manifest 的 `start_url`/`scope` 与 Service Worker 注册 scope 均为相对路径 `./`，在当前 Pages 下解析为 `/coinfall-pages/`；预缓存 URL 相对 worker 目录；支持安装及离线运行。
- 游戏只含虚拟游戏币，不含充值、真实支付或实物兑奖。真机调研来源、实现边界与可复现实验见[源码仓库的调研报告](https://github.com/Hugehard-Ltd/COINFALL/blob/main/docs/realistic-mechanics.md)；试玩实拍见[源码仓库 v3 录像说明](https://github.com/Hugehard-Ltd/COINFALL/blob/main/docs/playtest-videos/README.md)。

## 更新部署

在源码仓库执行 `npm run build:pages`，把新的 `dist/` 内容同步到本仓库根目录（保留 `.nojekyll`、`README.md` 与 `.git/`），提交并推送 `main`。等待 GitHub Pages 对对应提交报告 `built` 后，用全新浏览器会话访问线上地址，检查新入口包、真实触控与离线能力。

部署后需验证：新 `assets/index-*.js` 已在线上返回；新 Service Worker 成功接管并可整页离线重载；手持竖屏可以进入游戏、投币、切机台。更新日志应保留源提交、入口包与验证结果，便于回滚定位。
