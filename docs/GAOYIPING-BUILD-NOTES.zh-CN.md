# 思源个人版（gaoyiping 分支）构建笔记

记录 2026-12-30 首次在本机打通「内核 + 前端 + Electron + NSIS 安装包」全过程的环境前提、踩坑与固定命令。
本文件随 `gaoyiping` 分支提交，仅记录个人环境、个人补丁与本地构建方式，不代表上游行为。
文中含本机路径与代理端口等个人环境信息，公开 fork 上可见。

仓库：`D:\projects\siyuan`（fork `gaoyiping/siyuan`，upstream `siyuan-note/siyuan`）
分支模型：`master` = 上游纯镜像（永不提交个人改动）；`gaoyiping` = 镜像 + 个人补丁与本文档。

---

## 1. 环境快照与前提

| 项 | 值 / 位置 | 备注 |
|---|---|---|
| Node | v24.18.0（版本控制器切换） | 项目要求 `^24.15.0`；旧 v14 不可用 |
| pnpm | 12.6.0，经 `corepack pnpm` 调用 | 未全局安装 pnpm；不要混用独立安装版 |
| Go | 1.27.1 windows/amd64 | |
| C 编译器 | TDM-GCC 10.3.0，`C:\TDM-GCC-64\bin` | 安装向导无静默模式；装完新终端才进 PATH |
| Python | 3.15.2 | 仅官方打包前置脚本需要 |
| 代理 | `http://127.0.0.1:7890` | GitHub 直连慢/断时用；git 直连尚可 |
| 安全软件 | 奇安信天擎（Defender 实时保护关闭） | 见坑 4 |
| 持久化 go env | `CGO_ENABLED=1`、`CGO_CFLAGS=-D_WIN32_WINNT=0x0601` | `go env -w` 写入，**全局生效，影响其它 Go 项目** |

前端依赖已装：`app/node_modules`（`corepack pnpm install --registry https://registry.npmmirror.com`）。
Electron 二进制已下载（见坑 6）。

---

## 2. 踩坑清单（现象 → 根因 → 解法）

### 坑 1：内核编译报 `undefined: loadPlatformFonts`
- 根因：Windows 字体枚举走 cgo（`kernel/util/font_platform_windows.go` 调 DirectWrite）。本机 `CGO_ENABLED=0` 且无 C 编译器，该文件被构建标签排除。
- 解法：装 TDM-GCC；`go env -w CGO_ENABLED=1`；当前会话 PATH 早于安装时需手动前置 `C:\TDM-GCC-64\bin`。

### 坑 2：cgo 编译报 `WC_ERR_INVALID_CHARS undeclared`
- 根因：TDM-GCC 10.3 自带 Windows 头文件旧，该常量要求 `_WIN32_WINNT >= 0x0600`。
- 解法：`go env -w CGO_CFLAGS="-D_WIN32_WINNT=0x0601"`（不改源码）。

### 坑 3：exe 报「不是有效的 OS 平台应用程序」（最隐蔽）
- 现象：`go build` 成功、PE 头看似正常（MZ/PE/machine=0x8664），但 Windows 拒绝加载；gcc 自编小程序与纯 Go 程序均正常，**Go+cgo 外部链接的小程序同样失败**。
- 根因：TDM 老链接器把 Go 产物前三个调试节（`/4`、`/20`、`/36`）的 VirtualAddress 写成 `0xC0000000`，远超 SizeOfImage，加载器判无效。
  （曾误判为 `SizeOfHeaders` 未对齐，手工补齐无效，排除。）
- 解法：构建加 `-ldflags "-s -w"` 去掉调试信息，这些节消失。内核体积 300MB → 166MB。
- 不可行的替代：`-linkmode=internal` 对完整内核失败（`go-sqlite3` 强制外部链接）；对无 sqlite 的小程序可行。
- 根治备选：换 MSYS2 mingw-w64（新 binutils），未采用。

### 坑 4：webpack 压缩阶段 esbuild 写文件 `Access is denied`
- 现象：`esbuild-loader` 压缩大产物时落盘被拒；直接运行 `esbuild.exe --outfile=...` 也拒；普通子进程（cmd）与 gcc 写同目录正常；天擎无拦截日志。
- 根因：安全软件按特征拦截未签名的 `esbuild.exe` 的文件写入（与目录无关）。
- 解法：webpack 加 `--no-optimization-minimize` 关闭压缩（转译仍走 esbuild 内存通道，正常）。产物未压缩、体积偏大，功能完整。
  - 注意布尔开关写法：`--no-optimization-minimize` 有效；`--optimization-minimize=false` 会被 webpack-cli 报 Unknown option。
  - `webpack.electron.js` 本身 `minimize: false`，不受影响。
- 另：`pnpm run build` 内部用正则批量跑脚本（`pnpm run /build:.*/`），pnpm 12 报 `packages field missing or empty`；改为逐包执行。

### 坑 5：Electron 启动报 `Cannot read properties of undefined (reading 'getPath')`
- 根因：执行环境继承 `ELECTRON_RUN_AS_NODE=1`（本会话宿主自身是 Electron 应用），Electron 被当纯 Node 跑，`electron.app` 为 undefined。
- 解法：启动前 `Remove-Item Env:ELECTRON_RUN_AS_NODE`。用户自己的终端无此变量。

### 坑 6：Electron 二进制缺失
- 根因：Electron ≥42 起 `pnpm install` 不再自动下载二进制。
- 解法：`corepack pnpm run install:electron`（先设 `ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/`）。

### 坑 7：官方打包前置步骤需要 Visual Studio CRT
- 根因：`electron-builder.yml` 的 `beforePack` 跑 `scripts/prepare-ocr.py --runtime windows-amd64`，需 VS 的 VC/Redist CRT（本机无 VS，且涉及再分发许可）。
- 解法：个人配置 `app/electron-builder.gaoyiping.yml`（**不提交**，已加 `.git/info/exclude`）：去掉 `beforePack` 与 OCR extraResources，其余同官方；产物名加 `gaoyiping` 后缀。代价：个人包不含 OCR。

### 坑 8：浅克隆与图形工具的 fetch
- 初始 depth=1 无法 rebase/merge；已 `fetch --unshallow` 补全（33160 提交）。
- UGit 的「更新」按钮执行 `fetch --prune upstream`（全分支、不带 depth），曾拉全量并卡死；残留 `.git/shallow.lock` 需确认无相关 git 进程后删除。日常更新建议只用手动命令。

---

## 3. 固定命令

### 3.1 一键构建（仓库外脚本）
```powershell
pwsh -File D:\projects\siyuan-dev\build-all.ps1            # 内核+前端+Electron+安装包
pwsh -File D:\projects\siyuan-dev\build-all.ps1 -SkipInstaller
```

### 3.2 手动等价命令
```powershell
$env:Path = "C:\TDM-GCC-64\bin;" + $env:Path
# 内核（CGO 与宏已 go env -w 持久化）
cd D:\projects\siyuan\kernel
go build -tags "fts5 sqlcipher" -ldflags "-s -w" -o ../app/kernel/SiYuan-Kernel.exe .
# 前端四包（关压缩）
cd ..\app
corepack pnpm exec webpack --mode production --config webpack.config.js   --no-optimization-minimize
corepack pnpm exec webpack --mode production --config webpack.markdown.js --no-optimization-minimize
corepack pnpm exec webpack --mode production --config webpack.desktop.js  --no-optimization-minimize
corepack pnpm exec webpack --mode production --config webpack.export.js   --no-optimization-minimize
# Electron 主进程
corepack pnpm run build:electron
# 安装包（需代理下载 NSIS 资源）
$env:HTTP_PROXY = "http://127.0.0.1:7890"; $env:HTTPS_PROXY = "http://127.0.0.1:7890"
corepack pnpm exec electron-builder --config electron-builder.gaoyiping.yml --publish=never
# 产物：app\build\siyuan-<version>-gaoyiping-win.exe
```

### 3.3 开发运行（隔离工作空间，勿碰日常数据）
```powershell
# 内核：独立 home + 空工作空间
D:\projects\siyuan\app\kernel\SiYuan-Kernel.exe serve --mode=dev `
  --home-dir=D:\projects\siyuan-dev\home --workspace=D:\projects\siyuan-dev\workspace `
  --wd=D:\projects\siyuan\app
# 浏览器预览（普通浏览器，勿用 Electron UA 访问 /）
#   http://127.0.0.1:6806/stage/build/desktop/
# Electron 桌面（开发模式复用已在 6806 的外部内核）
cd D:\projects\siyuan\app
Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue
$env:NODE_ENV = "development"
.\node_modules\electron\dist\electron.exe .\electron-dist\main.js
```
**警告**：开发模式 Electron 若不带 `--workspace` 且外部内核未运行，会按默认工作空间
`C:\Users\iam\SiYuan`（日常数据）自启内核。务必先起隔离内核，或显式传 `--workspace`。

### 3.4 上游更新（节奏自定，无自动化）
```powershell
cd D:\projects\siyuan
git fetch upstream master
git checkout master;     git merge --ff-only upstream/master; git push origin master
git checkout gaoyiping;  git merge master;                    git push origin gaoyiping
# 冲突：手工解决后 git commit 再 push；之后如需新包跑 build-all.ps1
```

---

## 4. 个人补丁内容（提交 118b8b5b29）

| 文件 | 改动 |
|---|---|
| `kernel/model/conf.go` | `IsPaidUser()` 恒返回 true（不要求登录） |
| `kernel/model/sync.go` | `syncAdmission` 的登录要求仅对官方提供商生效 |
| `app/src/util/needSubscribe.ts` | 前端 `isPaidUser()` 恒返回 true |

效果：第三方存储（S3/WebDAV/本地）同步、快照、按需资源下载解锁；官方 SiYuan 云仍由服务端校验订阅，客户端改不动。
改动均带 `gaoyiping` 注释标记（前端注释会被 esbuild 转译去除，产物中靠函数体识别）。

---

## 5. 验证状态与已知限制

- 已验证：内核编译通过；前端四包 + Electron 主进程构建通过；NSIS 安装包产出（226.5MB）；桌面窗口启动并连上改过的内核；产物中确认 `isPaidUser` 返回 true。
- **未跑**：`app` 的 `pnpm run lint` / 前端测试、`kernel` 的 `go test`。依赖现已装齐，可补跑。
- 限制：个人包**不含 OCR**（坑 7）；**未签名**（SmartScreen 需「仍要运行」）；前端**未压缩**（坑 4）；与官方包同 appId/默认安装目录，共存需改安装目录。
- 打包配置 `app/electron-builder.gaoyiping.yml` 与 `.git/info/exclude` 均为本地-only，不进提交。
