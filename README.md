# TLSR825x Telink OTA Fast Logger

语言：中文 | [English](README.en.md)

这是一个面向 TLSR825x BLE SoC / 模块的单文件 WebBluetooth OTA 工具，当前主文件为：

`TelinkOTA_TLSR825x_fast_logger.html`

它用于在 Chrome / Edge 浏览器中连接 TLSR825x 蓝牙设备，选择 Telink 固件 `bin` 文件，并执行 OTA 升级，同时记录升级过程中的关键日志、耗时和吞吐参数。

## 来源与致谢

本工具的 OTA 协议流程参考了 pvvx 的 Web Telink OTA 工具：

<https://pvvx.github.io/ATC_MiThermometer/TelinkOTA.html>

在此基础上，结合 TLSR825x 设备 OTA 测试场景，使用 Codex 辅助进行了整理和优化，包括：

- 单 HTML 文件化，方便直接部署到 GitHub Pages 或本地 HTTPS 页面。
- 增加 OTA 日志面板，便于复测时保存浏览器侧操作记录。
- 增加可调吞吐参数，方便对比不同写入方式、分包大小和延时配置。
- 增加可配置蓝牙名称前缀，便于快速筛选 TLSR825x 目标设备。
- 增加升级耗时、速率、块计数等状态显示，方便分析 OTA 速度瓶颈。

本仓库不是 pvvx 项目的官方版本，也不代表 pvvx 对本工具的背书。发布或再分发前，请确认并遵守上游项目及本项目代码中涉及内容的许可证要求。

## 浏览器要求

WebBluetooth 需要浏览器和页面环境同时满足要求：

- 推荐使用最新版 Chrome 或 Edge。
- 页面需要通过 `https://` 打开。
- `http://localhost` 也可以用于本地调试。
- 直接双击本地 `file://` 文件通常无法正常使用 WebBluetooth。

## 快速使用

1. 打开页面。
2. 点击“连接”。
3. 在浏览器弹出的蓝牙设备列表中选择目标 TLSR825x 设备。
4. 选择要升级的 Telink `bin` 固件。
5. 按需要调整吞吐参数。
6. 点击“开始 OTA”。
7. 升级完成后保存页面日志，用于后续分析。

设备名前缀默认留空，和 pvvx 工具保持一致；输入框灰色示例为：

- `LYWSD03,ATC`

如果只想筛选特定设备，可以在页面中填写一个或多个逗号分隔的设备名前缀。

## 放到 GitHub 的推荐方式

建议新建一个干净的小仓库，只放公开需要的文件，不要直接把整个 `testLog` 目录推到公开仓库。`testLog` 目录里可能包含抓包、串口日志、设备地址、测试记录等信息。

GitHub 本身不会自动翻译 README。常见做法是在仓库里同时放：

- `README.md`：默认展示的中文说明。
- `README.en.md`：英文说明。
- 在两个文件顶部互相放 Markdown 链接，实现“点击蓝链切换语言”。

推荐仓库结构：

```text
tlsr825x-telink-ota-fast-logger/
├─ index.html
├─ README.md
└─ README.en.md
```

其中：

- 将 `TelinkOTA_TLSR825x_fast_logger.html` 复制或重命名为 `index.html`。
- 将 `README.md` 和 `README.en.md` 放在仓库根目录。

## GitHub Pages 发布步骤

在 GitHub 网站上：

1. 新建仓库，例如 `tlsr825x-telink-ota-fast-logger`。
2. 上传 `index.html`、`README.md` 和 `README.en.md`。
3. 进入仓库 `Settings`。
4. 打开 `Pages`。
5. `Build and deployment` 选择 `Deploy from a branch`。
6. Branch 选择 `main`，目录选择 `/root`。
7. 保存后等待 GitHub Pages 部署完成。

部署成功后，页面地址通常类似：

```text
https://<你的GitHub用户名>.github.io/tlsr825x-telink-ota-fast-logger/
```

## 命令行发布示例

如果本机已经安装并配置好 Git，可以用下面的方式创建一个独立仓库：

```powershell
mkdir tlsr825x-telink-ota-fast-logger
cd tlsr825x-telink-ota-fast-logger

copy "<存放本工具的目录>\TelinkOTA_TLSR825x_fast_logger.html" index.html
copy "<存放本工具的目录>\README.md" README.md
copy "<存放本工具的目录>\README.en.md" README.en.md

& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" init
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" add index.html README.md README.en.md
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" commit -m "Add TLSR825x Telink OTA fast logger"
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" branch -M main
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" remote add origin https://github.com/<你的GitHub用户名>/tlsr825x-telink-ota-fast-logger.git
& "D:\workDir\workSoft\tools\PortableGit\bin\git.exe" push -u origin main
```

然后按上面的 GitHub Pages 步骤启用网页发布。

## 注意事项

- OTA 升级前确认电源稳定，避免升级过程中断电。
- 确认选择的是目标 TLSR825x 设备对应固件。
- 如果设备正在执行电磁阀测试，建议先通过固件侧逻辑暂停测试或确认 OTA 前已关闭电磁阀动作。
- 页面参数过于激进可能导致升级失败，应结合抓包、浏览器日志和串口日志逐步调整。
- 公开发布前请删除抓包文件、串口日志、临时 JSON、固件 bin 等不适合公开的文件。

## 适用范围

本工具主要用于 TLSR825x 设备测试固件的 OTA 复测和吞吐调优。不同 Telink 设备可能需要调整 OTA Service UUID、Characteristic UUID、设备名前缀或固件校验逻辑。
