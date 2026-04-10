# 猛男粉 (Tough Guy Pink)

**中文：** 深色 VS Code / Cursor 颜色主题：深蓝背景搭配粉系前景与强调色。  
**English:** A dark color theme for VS Code / Cursor: deep navy background with pink accents.

---

## 预览 / Preview

<!-- Marketplace 需要公网 https 图片；代码推送到下面仓库的 main 分支后显示正常。 -->
<!-- Marketplace needs a public https image; works after this repo is on GitHub (main). -->

![Theme Preview](https://raw.githubusercontent.com/simongu-mullenlowe/tough-guy-pink/main/images/ScreenShot.png)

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

**中文：** 本目录即扩展根目录（与 [VS Code 主题扩展示例](https://github.com/microsoft/vscode-extension-samples) 一致）。用 VS Code / Cursor **打开本文件夹**，按 **F5** 可启动 Extension Development Host 预览主题。

**English:** This folder is the extension root (same layout as the [VS Code theme sample](https://github.com/microsoft/vscode-extension-samples)). Open **this folder** and press **F5** to launch the Extension Development Host.

```bash
# 在扩展根目录执行 / Run in the extension root
npx @vscode/vsce package
```

**中文：** 会生成 `tough-guy-pink-<version>.vsix`，可通过 **Install from VSIX...** 安装。  
**English:** Produces `tough-guy-pink-<version>.vsix`; install via **Install from VSIX...**.

### GitHub 与 Marketplace 两套 ID / GitHub vs Marketplace

**中文：**

- **GitHub 用户名：** `simongu-mullenlowe` → 源码仓库：<https://github.com/simongu-mullenlowe/tough-guy-pink>  
- **Marketplace 发布者 ID：** `SimonGu`（`package.json` 的 `publisher`），与 GitHub 用户名可以不同；展示名称仍可用 “Simon Gu” 等。

**English:**

- **GitHub username:** `simongu-mullenlowe` → source repo: <https://github.com/simongu-mullenlowe/tough-guy-pink>  
- **Marketplace publisher ID:** `SimonGu` (`publisher` in `package.json`); this can differ from your GitHub username. Display name can still be “Simon Gu”, etc.

### 首次推送到 GitHub / First push to GitHub

**中文：** 在 GitHub 创建空仓库 **`simongu-mullenlowe/tough-guy-pink`**（不要勾选自动添加 README，以免与本地提交冲突），然后在本目录执行：

**English:** Create an empty GitHub repo **`simongu-mullenlowe/tough-guy-pink`** (do not add a README on GitHub if you already have local commits), then run:

```bash
git branch -M main
git remote add origin git@github.com:simongu-mullenlowe/tough-guy-pink.git
# 或 HTTPS / or HTTPS:
# git remote add origin https://github.com/simongu-mullenlowe/tough-guy-pink.git
git push -u origin main
```

若尚未 `git init`，可先：`git init && git add . && git commit -m "Initial commit"` 再执行上面三行。  
**English:** If you have not run `git init` yet: `git init && git add . && git commit -m "Initial commit"` then the lines above.

### 发布 Marketplace / Publishing to the Marketplace

**中文：** 每次上传前递增 `package.json` 的 `version`（例如 `0.0.6` → `0.0.7`），或使用 `vsce publish patch`。

**English:** Bump `version` before each upload (e.g. `0.0.6` → `0.0.7`), or use `vsce publish patch`.

---

## 许可证 / License

MIT
