# 猛男粉 (Tough Guy Pink)

**中文：** 深色 VS Code / Cursor 颜色主题：深蓝背景搭配粉系前景与强调色。  
**English:** A dark color theme for VS Code / Cursor: deep navy background with pink accents.

---

## 预览 / Preview

<!-- CN: Marketplace 需要公网 https 图片；推送到 GitHub 后下图即可正常显示。 -->
<!-- EN: Marketplace requires a public https image URL; the preview works after you push this repo to GitHub. -->

![Theme Preview](https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/tough-guy-pink/main/images/ScreenShot.png)

---

## 使用 / Usage

**中文：**

1. 安装扩展后，打开命令面板（`Cmd+Shift+P` / `Ctrl+Shift+P`）
2. 选择 **Preferences: Color Theme**
3. 选择 **猛男粉 (Tough Guy Pink) - Dark**

**English:**

1. After installing the extension, open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Choose **Preferences: Color Theme**
3. Select **猛男粉 (Tough Guy Pink) - Dark**

---

## 仓库与本地开发 / Repository & local development

**中文：** 本目录即扩展根目录（与 [VS Code 主题扩展示例](https://github.com/microsoft/vscode-extension-samples) 一致：`package.json` 与 `themes/` 位于仓库根目录）。请用 VS Code / Cursor **打开本文件夹**（包含 `package.json` 的那一层），按 **F5** 可启动 Extension Development Host 预览主题。

**English:** This folder is the extension root (same layout as the [VS Code theme sample](https://github.com/microsoft/vscode-extension-samples): `package.json` and `themes/` at the repo root). Open **this folder** in VS Code / Cursor (the directory that contains `package.json`) and press **F5** to launch the Extension Development Host.

```bash
# 在扩展根目录执行 / Run in the extension root
npx @vscode/vsce package
```

**中文：** 会生成 `tough-guy-pink-<version>.vsix`，可在 VS Code 中通过 **Install from VSIX...** 安装。  
**English:** This produces `tough-guy-pink-<version>.vsix`, which you can install via **Install from VSIX...** in VS Code.

### GitHub 用户名与 Marketplace 发布者 / GitHub vs Marketplace publisher

**中文：** 这是两套互不相干的 ID：  
- **GitHub**：个人资料页 URL 里的用户名（建议全小写），用于 `repository`、预览图 `raw.githubusercontent.com/...`、`git remote`。请把下面所有 **`YOUR_GITHUB_USERNAME`** 换成你的真实 GitHub 用户名。  
- **Marketplace `publisher`**：在 [发布者管理页](https://marketplace.visualstudio.com/manage) 上的 **Publisher ID**。若你**不是** `SimonGu`，请打开 `package.json` 把 `"publisher"` 改成你的发布者 ID（已上架扩展的 ID 不要随便改，否则会变成“另一个扩展”）。

**English:** These are two different identifiers:  
- **GitHub:** the username in your profile URL (often lowercase), used for `repository`, the README preview image URL, and `git remote`. Replace every **`YOUR_GITHUB_USERNAME`** below with yours.  
- **Marketplace `publisher`:** your **Publisher ID** on the [publisher management](https://marketplace.visualstudio.com/manage) page. If you are **not** `SimonGu`, set `"publisher"` in `package.json` accordingly (do not change it lightly if the extension is already published under another ID).

### 首次推送到 GitHub / First push to GitHub

**中文：**

1. 将全文 **`YOUR_GITHUB_USERNAME`**（含 `package.json`、本页预览图 URL）替换为你的 GitHub 用户名。  
2. 在 GitHub 新建仓库 **`YOUR_GITHUB_USERNAME/tough-guy-pink`**（仓库名可改，但要与 `repository.url` 一致）。  
3. 在本目录执行下方命令（HTTPS 或 SSH 二选一）。

**English:**

1. Replace **`YOUR_GITHUB_USERNAME`** everywhere (including `package.json` and the preview image URL above).  
2. Create **`YOUR_GITHUB_USERNAME/tough-guy-pink`** on GitHub (you may change the repo name, but keep URLs in sync).  
3. Run the commands below (HTTPS or SSH).

```bash
git init
git add .
git commit -m "Initial commit: tough-guy-pink theme"
git branch -M main
# HTTPS:
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/tough-guy-pink.git
# 或 SSH / or SSH:
# git remote add origin git@github.com:YOUR_GITHUB_USERNAME/tough-guy-pink.git
git push -u origin main
```

### 发布 Marketplace / Publishing to the Marketplace

**中文：** 每次上传前请将 `package.json` 的 `version` **递增**（例如 `0.0.6` → `0.0.7`），否则通常会提示版本已存在；也可使用 `vsce publish patch`。若 fork 本仓库自行发布，请把 `publisher` 改成你在 [Marketplace](https://marketplace.visualstudio.com/manage) 的发布者 ID。

**English:** Bump `version` in `package.json` before each upload (e.g. `0.0.6` → `0.0.7`), or the Marketplace will reject duplicate versions; you can also use `vsce publish patch`. If you fork and publish under your own account, change `publisher` to your ID on the [publisher management](https://marketplace.visualstudio.com/manage) page.

---

## 许可证 / License

MIT
