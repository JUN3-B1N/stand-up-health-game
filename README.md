# 四周健康打卡 · 游戏与报名

《今天，能不能站起来》健康习惯小游戏 + 四周健康打卡报名页。两个页面都是单文件 H5，零外部依赖，已部署到 GitHub Pages。

## 在线地址

- 游戏入口（二维码指向这里）：<https://jun3-b1n.github.io/stand-up-health-game/game.html>
- 报名页：<https://jun3-b1n.github.io/stand-up-health-game/register.html>
- 仓库：<https://github.com/JUN3-B1N/stand-up-health-game>

扫码后进入游戏，完成 5 个场景到达结局页，点击 **报名4周打卡**，会自动带着 `source=game`、`ending`、`score`、`social`、`batch`、`from=game_ending` 跳转到报名页。

<img src="qr/stand-up-game-qr-card.png" width="300" alt="扫码开始游戏：四周健康打卡">

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `game.html` | 游戏页。`CONFIG.registrationUrl` 为 `register.html`，结局页报名按钮据此拼接参数并跳转 |
| `register.html` | 四周健康打卡报名页，接收并展示来源参数 |
| `index.html` | 站点根路径入口，自动跳转到 `game.html`，方便直接访问 <https://jun3-b1n.github.io/stand-up-health-game/> |
| `qr/stand-up-game-qr-card.png` | 带标题和说明的二维码卡片（适合插入 PPT） |
| `qr/stand-up-game-qr.png` | 纯二维码 PNG（白底，适合自行排版） |
| `qr/stand-up-game-qr.svg` | 纯二维码 SVG（矢量，缩放不糊） |
| `.nojekyll` | 关闭 GitHub Pages 的 Jekyll 处理 |

## 二维码

二维码内容为：

```text
https://jun3-b1n.github.io/stand-up-health-game/game.html
```

只要仓库名、GitHub 用户名和 `game.html` 文件名不变，后续修改游戏内容不需要重做二维码。如果把仓库改名，或把 `game.html` 改名，需要同步生成新二维码。

## 更新 GitHub 上的内容

GitHub Pages 当前配置：`main` 分支 / 根目录（/）。仓库已公开。

**方法一：在网页上改文字**

1. 打开仓库并进入要修改的文件（如 `game.html` 或 `register.html`）。
2. 点击右上角铅笔图标编辑。
3. 点击 **Commit changes...** 提交。
4. 等待约 1–2 分钟，刷新在线页面即可看到变化。

**方法二：上传本地文件覆盖**

1. 打开仓库主页，点击 **Add file → Upload files**。
2. 把桌面文件夹里的 `game.html`、`register.html`（以及需要时的 `index.html`）拖进去。
3. 确认覆盖同名文件，点击 **Commit changes**。
4. 等 1–2 分钟后刷新在线页面；手机浏览器可能需要强制刷新或清缓存。

不需要重新创建仓库，也不要改动 **Settings → Pages** 的来源；除非要重建站点，才在 Settings → Pages 里选择 `Deploy from a branch`、分支 `main`、目录 `/ (root)` 并保存。

## 报名数据说明

报名页是纯前端页面：填写的信息只保存在**报名者本人手机/电脑的浏览器 localStorage**（key：`health_checkin_registrations`），不会上传到 GitHub 或服务器。管理端（`register.html?admin=1&key=...`）也只能看到当前这台设备上的报名记录。

用于现场“扫码体验游戏 + 完成报名流程”没有问题；如果要真正汇总所有人的报名信息，需要另外接入服务端接口或受控表单。页面不收集身份证号、健康诊断、体检结果或病史。
