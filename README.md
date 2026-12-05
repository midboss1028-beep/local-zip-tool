# LocalZip — 纯本地浏览器文件夹 ZIP 压缩工具

LocalZip creates ZIP archives entirely in your browser, even offline. Your files stay on your device. On macOS, Finder’s built-in Compress command can include hidden files such as .DS_Store. LocalZip excludes hidden files and folders by default and lets you review exactly what goes into the archive.

**LocalZip** 是一款轻量、零依赖构建、完全在用户本地浏览器内存中运行的 Web 端文件夹压缩工具。无需将任何文件上传至服务器，即可快速将本地多层文件夹打包为 `.zip` 压缩包并导出下载。

---

## ✨ 核心特性

- **100% 本地离线处理**：基于浏览器原生 File API 与 [JSZip](https://stuk.github.io/jszip/) 在本地内存中完成读取与压缩，绝不上传任何用户数据，保障隐私与数据安全。
- **双模式文件夹导入**：
  - 支持点击按钮调用系统文件夹选择器（`webkitdirectory`）。
  - 支持直接将本地文件夹拖拽至页面区域（基于 `webkitGetAsEntry` 递归遍历子目录）。
- **智能目录预览与筛选**：
  - 自动统计已选文件数量与总体积。
  - 内置实时路径/文件名搜索框，支持全选、全不选与单文件精细勾选。
  - 默认提供“排除隐藏文件”开关（自动过滤 `.DS_Store`、`.git` 等隐藏文件）。
- **灵活的压缩选项**：
  - 自定义输出 `.zip` 文件名称（默认自动提取所选文件夹名称）。
  - 支持 **4 档压缩级别**：`0 - 仅存储`、`1 - 快速压缩`、`6 - 标准压缩`、`9 - 极限压缩`。
  - 支持切换是否保留最外层根目录。
- **实时打包进度与压缩统计**：实时展示压缩百分比与当前处理文件路径，完成后自动触发下载并计算空间节省率。

---

## 📁 目录结构

```text
local-zip-tool/
├── index.html      # 应用完整源码（包含界面结构、Tailwind 样式与 JSZip 压缩逻辑）
├── vendor/         # 本地 CSS、JSZip 及第三方许可
├── README.md       # 项目说明文档
└── .gitignore      # Git 忽略规则配置
```

---

## 🚀 快速开始

### 1. 本地直接运行
由于本项目采用纯前端单文件架构，无需安装 Node.js 或任何构建工具：
1. 下载或克隆本仓库到本地。
2. 保留同目录的 vendor 文件夹。直接双击 `index.html` 在现代浏览器（Chrome、Edge、Firefox、Safari）中打开即可使用。

### 2. 使用本地静态服务器运行（可选）
如果你希望通过 HTTP 协议访问，可使用任意静态服务器启动：

```bash
# 使用 Python 3 内置服务器
python3 -m http.server 8080

# 或使用 Node.js npx serve
npx serve .
```
随后在浏览器打开 `http://localhost:8080` 即可。

### 3. 部署到 GitHub Pages
1. 将代码推送到你的 GitHub Public 仓库。
2. 进入仓库的 **Settings** -> **Pages**。
3. 在 **Build and deployment** -> **Source** 中选择 `Deploy from a branch`，分支选择 `main` / `/ (root)` 并保存。
4. 等待约 1 分钟即可获得在线访问地址。

---

## 🌐 浏览器兼容性

| 浏览器 | 文件夹选择 (`webkitdirectory`) | 拖拽文件夹 (`webkitGetAsEntry`) | 状态 |
| :--- | :---: | :---: | :---: |
| Google Chrome (≥ 49) | ✅ | ✅ | 完全支持 |
| Microsoft Edge (≥ 79) | ✅ | ✅ | 完全支持 |
| Safari (≥ 11.1) | ✅ | ✅ | 完全支持 |
| Firefox (≥ 50) | ✅ | ✅ | 完全支持 |

> **注意**：受限于浏览器单标签页内存上限，建议单次压缩的文件夹总体积控制在 **1 GB ~ 2 GB** 以内，以避免大文件在内存中序列化 Blob 时触发浏览器内存溢出（OOM）。

---

## 🛠️ 技术栈

- **HTML5 File & Directory API**：`webkitdirectory` / `DataTransferItem.webkitGetAsEntry()`
- **Tailwind CSS（本地预编译样式）**：响应式现代化 UI 布局
- **JSZip v3.10.1（本地文件）**：纯 JavaScript 客户端 ZIP 归档生成引擎

---

## 📄 开源协议

本项目基于 [MIT License](https://opensource.org/licenses/MIT) 开源，欢迎自由使用、修改与分发。
