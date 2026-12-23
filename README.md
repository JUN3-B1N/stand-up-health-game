# 今天，能不能站起来

久坐办公族健康习惯小游戏 · 单文件 H5 · 移动端优先 · 零外部依赖

## 运行

直接用浏览器打开 `index.html` 即可，无需安装、构建或联网。页面最大宽度 480px，在手机 375px 宽度下布局正常。完整体验“结局页 → 报名页”时，需要保留同级的 `signup/index.html`（或把 `CONFIG.registrationUrl` 改成你的报名页地址）。

## 修改报名链接

打开 `index.html`，在 `<script>` 顶部的 `CONFIG` 中修改：

```js
const CONFIG = {
  // 本工程实际报名页为 signup/index.html；若报名页改名为 register.html，请同步改这里。
  registrationUrl: "signup/index.html",
  batch: "2026Q1",
  gameTitle: "今天，能不能站起来",
  shareTextPrefix: "我在《今天，能不能站起来》里的结局是："
};
```

- 只有到达结局页并点击“报名4周打卡”才会跳转，游戏过程中不会自动跳转。
- 跳转前会记录 `register_click` 埋点，并带上当前 `ending`、`score`、`social`。
- 跳转地址为：`registrationUrl?source=game&ending=<结局id>&score=<总分>&social=<社交标签次数>&batch=<batch>&from=game_ending`。默认不传 `team`；如果后续在游戏中收集班组并写入 `state.team`，会自动附加 `team` 参数。
- `registrationUrl` 留空时不跳转，结局页会提示“报名入口暂未开放，请联系活动组织者。”；URL 无效、协议不支持或跳转抛出异常时会提示“跳转失败，请手动扫码或联系组织者”。
- `shareTextPrefix` 是原有分享文本的前缀，继续保留以保持分享结果不变。
- 如果部署时游戏页与报名页位于同一目录，且报名页文件名为 `register.html`，只需把 `registrationUrl` 改为 `"register.html"`。

## 查看匿名埋点数据

数据只保存在当前浏览器的 `localStorage` 中，不会上传，也不包含姓名、工号、手机号等个人信息。

- `health_game_records`：每完成一局追加一条匿名记录，字段为  
  `{ timestamp, score, socialCount, choices: [{ sceneId, optionId, tag, score }], endingId }`
- `health_game_events`：事件埋点数组，包含 `game_start`、`scene_view`、`option_select`、`ending_view`、`replay`、`register_click`、`share_click` 等事件；其中 `register_click` 的 payload 为 `{ ending, score, social }`。
- 每次 `track()` 调用也会在浏览器控制台输出 `[health-game] 事件名 payload`。

在浏览器开发者工具 Console 中查看：

```js
JSON.parse(localStorage.getItem("health_game_records"))
JSON.parse(localStorage.getItem("health_game_events"))
```

清空本机测试数据：

```js
localStorage.removeItem("health_game_records");
localStorage.removeItem("health_game_events");
```

## 替换文案数据

打开 `index.html`，找到脚本顶部的 `const DATA = { ... };`，直接修改其中的字符串即可。剧情、选项、反馈、结局、建议和推荐微行动均由 `DATA` 渲染。

替换时请注意：

- `scenes` 当前为 5 个场景、每个 3 个选项，`score` 为 0—2 分，总分最高 10 分；进度条和总分分母会自动按数据计算。
- `tag: "社交"` 用于统计 `socialCount`，请保留该精确写法。
- `endings` 的 `id` 需保留 `risk`、`awakening`、`micro`、`team`，评分逻辑按这四个 id 查找结局。
- 保持 `DATA` 为合法 JavaScript 对象；字符串内如出现双引号，请用 `\"` 转义。
- 若替换标题且希望分成两行显示，可在标题中使用全角逗号“，”；页面会在该逗号后换行。
