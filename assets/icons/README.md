# 原版 macOS 图标（真实位图接入）

机制：**优先加载 `assets/icons/<key>.png` 真实图标，加载失败自动回退内置 SVG**。新增／替换图标不需要改代码。

## 素材来源与处理

全部图标来自你上传的 `Icons.zip` 与 `Icons1–4`（elrumo 社区 macOS 图标集，`.icns` 格式）。

提取脚本**直接解析 ICNS 容器**，而不是用系统工具转换：

1. 读取 `icns` 头（`icns` + 总长度），逐个遍历元素块（`ic10` / `ic14` / `ic09` / `ic13` / `ic08` …）；
2. 每块尝试用 Pillow 解码，取**像素尺寸最大**的那一块。多数图标是内嵌 PNG（`ic10` = 1024px）；
3. `Keynote` / `Pages` / `Numbers` 的 `ic10` 块是 **JPEG-2000** 编码（魔数 `jP  `），同样解码成功，拿到 1024px 原图；
4. 统一用 LANCZOS 缩到 512×512 输出，保持原图的留白与圆角比例（不做裁切，避免破坏官方视觉重量）。

## 已接入的 33 个应用图标

| 文件 | 应用 | 文件 | 应用 |
|---|---|---|---|
| `finder.png` | 访达 | `stocks.png` | 股市 |
| `launchpad.png` | 启动台 | `news.png` | 新闻 |
| `safari.png` | Safari | `voicememos.png` | 语音备忘录 |
| `mail.png` | 邮件 | `dictionary.png` | 词典 |
| `messages.png` | 信息 | `fontbook.png` | 字体册 |
| `maps.png` | 地图 | `diskutility.png` | 磁盘工具 |
| `photos.png` | 照片 | `script_editor.png` | 脚本编辑器 |
| `facetime.png` | FaceTime | `stickies.png` | 便签 |
| `calendar.png` | 日历（原图） | `timemachine.png` | 时间机器 |
| `notes.png` | 备忘录 | `sysinfo.png` | 系统信息 |
| `reminders.png` | 提醒事项 | `console.png` | 控制台 |
| `music.png` | 音乐 | `keychain.png` | 钥匙串访问 |
| `podcasts.png` | 播客 | `automator.png` | 自动操作 |
| `tv.png` | TV | `appstore.png` | App Store |
| `books.png` | 图书 | `settings.png` | 系统设置 |
| `terminal.png` | 终端 | `calculator.png` | 计算器 |
| `textedit.png` | 文本编辑 | `preview.png` | 预览 |

## 另外两枚素材

| 文件 | 说明 |
|------|------|
| `calendar-blank.png` | 日历底图：已擦除原图固定的 “JUL 17”，供叠加系统实时月份与日号。红顶、圆角、渐变全部保留 |
| `folder.png` | 系统蓝色文件夹（256px），桌面与访达的文件夹图标统一用它 |

> 日历图标的实际渲染 = `calendar-blank.png` + SVG 动态文字，所以图标上的月份与日号**永远跟随系统时间**。

## 唯一回退到 SVG 的：废纸篓

`trash.png` —— 你提供的 5 个分卷里均无废纸篓相关 `.icns`（已检索 `trash / bin / waste / recycle / empty / full` 等关键词）。

目前用内置 SVG 重绘：半透明玻璃桶身、椭圆桶口、内壁竖纹、底部投影，贴近 Big Sur 的废纸篓质感。若想换成字面原版：

1. 在 Mac 上运行 `assets/extract-macos-icons.sh` 导出 `trash.png`（源在 `/System/Library/CoreServices/Dock.app/Contents/Resources/`）；
2. 或传入含 `Trash.icns` 的分卷，我转成 PNG 接入。

放进 `assets/icons/` 后，把 `index.html` 里的 `SVG_ONLY = { trash: 1 }` 改成 `{}` 即自动替换，无需其他改动。

## 命名规范

文件名 = `APPS` 对象里的 key（如 `script_editor`、`voicememos`、`calendar`）。要加新应用，放入 `<key>.png` 并在 `APPS` 里登记同名 key 即可。

> 图标版权归 Apple Inc. 所有，此处仅用于个人学习与前端演示，请勿商用。
