# 四周健康打卡 · 报名页

一个可直接运行的移动端 H5 报名页：单文件 `index.html`，内嵌 CSS 与原生 JavaScript，无构建步骤、无外部框架、无网络资源、无图片外链。适用于“四周健康打卡活动”的报名环节，不是医疗诊断工具。

本目录就是一份完整可部署的报名页。推荐以 `/signup/` 路径部署，例如 `https://your-domain/signup/`；如果单独使用，也可以放到任意目录或独立域名。

## 本地预览

直接双击 `index.html` 即可预览；如果要在浏览器里完整测试复制、本地存储等功能，建议启动静态服务器：

```bash
cd signup
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000/?source=game&ending=team&team=生产一班&batch=2026Q1
```

页面不会调用任何外部 API，报名记录只保存在当前浏览器的 `localStorage` 中。

## 1. 修改活动配置

打开 `index.html`，找到脚本顶部 `CONFIG`：

```js
const CONFIG = {
  activityName: "四周健康打卡",
  batch: "2026Q1",
  startDate: "2026-01-05",
  endDate: "2026-02-01",
  checkinUrl: "",
  gameUrl: "",
  contactName: "活动组织者",
  contactInfo: "企业微信群/内线电话",
  adminKey: "change-me",
  teams: ["综合部", "生产一班", "生产二班", "外勤组", "其他"],
  goals: [
    "50分钟起身法",
    "午间10分钟快走",
    "工间拉伸",
    "少喝甜饮料",
    "早睡20分钟",
    "班组工间操"
  ]
};
```

| 字段 | 作用 | 修改说明 |
| --- | --- | --- |
| `activityName` | 活动名称/页面品牌名 | 改为活动正式名称 |
| `batch` | 默认活动批次 | 会进入报名编号，如 `HC-2026Q1-4821`；URL 的 `batch` 合法时以 URL 为准 |
| `startDate` / `endDate` | 活动起止日期 | 格式固定为 `YYYY-MM-DD`，用于页面日期与天数显示，不参与编号生成 |
| `checkinUrl` | 打卡入口地址 | 可填完整 URL 或相对地址；留空时成功页提示“请联系活动组织者获取打卡入口” |
| `gameUrl` | 游戏入口地址 | 可填完整 URL 或相对地址；留空时成功页隐藏“返回游戏”按钮 |
| `contactName` / `contactInfo` | 成功页活动联系人 | 分别显示为联系人姓名/称呼和联系渠道说明 |
| `adminKey` | 管理端密钥 | 默认 `change-me`。公开部署前务必改成自己的密钥，并只发给活动管理员 |
| `teams` | 部门/班组下拉选项 | 数组项即选项；URL 的 `team` 只有与数组项完全一致时才会预选 |
| `goals` | 微行动目标多选项 | 数组项即选项；页面要求选 1—2 项，至少选 1 项 |

修改并保存后刷新页面即可生效，不需要重新构建。`checkinUrl` 和 `gameUrl` 只允许 `http:`、`https:` 或相对地址；其他协议会被忽略。

## 2. 部署后得到报名链接

1. 把 `index.html` 上传到任意静态托管/内网静态服务器/对象存储（Nginx、Apache、GitHub Pages、企业文件服务器均可），不需要后端。
2. 保持本目录结构部署时，报名链接就是：

   ```text
   https://your-domain/signup/
   ```

   也可以使用 `https://your-domain/signup/index.html`。如果单独部署到其他目录或独立域名，链接相应替换即可，只要最终能访问到这份 `index.html`。
3. 把打卡页地址填入 `CONFIG.checkinUrl`，把游戏页地址填入 `CONFIG.gameUrl`。
4. 在游戏页的报名入口（例如游戏页自己的 `registrationUrl` 配置或“报名4周打卡”按钮跳转地址）填入报名链接，并按下一节拼接 URL 参数。例如：

   ```text
   https://your-domain/signup/?source=game&ending=team&team=%E7%94%9F%E4%BA%A7%E4%B8%80%E7%8F%AD&batch=2026Q1
   ```

   游戏里有多个结局时，让 `ending` 跟着当前结局动态变化（例如 `risk`、`awakening`、`micro`、`team`）。

> 当前工程中，配套游戏页位于上一级目录的 `index.html`，因此报名页单独放在 `signup/` 子目录，避免互相覆盖。部署时也建议保留这个路径区别，或分别使用独立目录/域名。上线后请优先使用 HTTPS；剪贴板 API 在非安全上下文中会走降级方案，复制失败时页面会给出提示。

## 3. 用 URL 参数区分来源

页面加载时解析以下查询参数，并保留在当前地址栏中；它们只用于预填、来源提示和报名统计，不用于公开排名：

| 参数 | 示例 | 说明 |
| --- | --- | --- |
| `source` | `game`、`poster`、`group` | 来源渠道。报名记录和统计中使用原始值，页面展示可映射为中文 |
| `ending` | `risk`、`awakening`、`micro`、`team` | 游戏结局 id；会显示在来源提示/成功页中，并写入记录 |
| `team` | `生产一班` | 部门/班组。仅当它与 `CONFIG.teams` 中的某项完全一致时自动预选 |
| `batch` | `2026Q1` | 覆盖默认批次；最多 20 位，只接受字母、数字、下划线、连字符，不合法时回退到 `CONFIG.batch` |
| `from` | `poster_qr`、`wecom_group` | 跳转来源说明，可选；会写入报名记录并出现在导出的 CSV 中 |

示例：

```text
# 游戏结局页跳转：source + ending + 预选班组
https://your-domain/signup/?source=game&ending=team&team=%E7%94%9F%E4%BA%A7%E4%B8%80%E7%8F%AD&batch=2026Q1

# 海报二维码
https://your-domain/signup/?source=poster&batch=2026Q1

# 班组群/企业群转发，指定生产二班
https://your-domain/signup/?source=group&team=%E7%94%9F%E4%BA%A7%E4%BA%8C%E7%8F%AD&batch=2026Q1
```

中文班组名在 URL 中建议做 URL 编码（浏览器直接输入中文时通常也会自动编码）。

`source=game` 时，报名页来源提示为：

> 你从《今天，能不能站起来》来到报名页

带结局时会显示为“你从《今天，能不能站起来》来到报名页，带着「班组带动型」结局继续出发。”这样的句子；其他来源显示“来源：xxx”。来源中文映射在 `COPY.source.labels`，结局中文映射在 `COPY.source.endingLabels`，没有配置的值会原样展示。报名成功页会同时展示中文标签和原始 id（如“游戏《今天，能不能站起来》（game）”）。

## 4. 进入管理端、导出 CSV

在报名链接后加 `admin=1&key=<CONFIG.adminKey>` 即可打开管理面板。使用默认密钥时：

```text
https://your-domain/signup/?admin=1&key=change-me
```

公开部署前请先修改 `CONFIG.adminKey`，再使用新密钥访问；如果密钥里包含 `&`、`#`、空格等字符，请先在 URL 中做 URL 编码。普通页面不会显示管理入口；`admin=1` 但密钥不匹配时会显示“管理入口不可用”，不显示任何统计或报名信息。

管理面板提供：

- 报名总数、覆盖班组数、已留联系方式人数；
- 目标分布、班组分布、来源分布；
- **导出CSV**：默认勾选“CSV 中脱敏联系方式”（手机号如 `138****1234`），取消勾选才会导出完整联系方式。CSV 带 UTF-8 BOM，可直接用 Excel/WPS 打开；
- **清空本地演示数据**：点击后还需在弹窗中确认，才会删除本浏览器保存的全部报名记录。

说明：

- 管理面板从不显示联系方式明文；成功页也不展示完整联系方式。CSV 默认脱敏，只有管理员主动取消勾选时才导出完整值。
- 数据仅保存在当前浏览器的 `localStorage`（key：`health_checkin_registrations`），不会汇总其他人的报名，换设备/换浏览器看不到已有数据；也没有服务端接口。
- 管理密钥写在页面源码里，纯前端校验只适合轻量演示，不能替代真实权限控制。正式活动如果需要真实统计和权限管理，请将报名数据接入服务端/受控后台。

## 5. 替换文案

大部分活动文案集中在脚本里的 `COPY` 对象：

- 报名页标题与副标题：`COPY.signup.title`、`COPY.signup.subtitle`；
- 活动说明：`COPY.activity.items`（每项含 `icon`、`label`、`text`），支持 `{weeks}`、`{range}`、`{days}`、`{minutes}` 占位符；
- 每日耗时：`COPY.dailyMinutes`；
- 四周规则/时间线：`COPY.success.timeline.items`（可改周次、阶段名、动作说明）；
- 加入方式：`COPY.success.join.steps`，支持 `{reminder}` 占位符；
- 知情同意：`COPY.form.consent.text`；
- 底部固定声明：`COPY.legal`；
- 来源/结局展示名称：`COPY.source.labels`、`COPY.source.endingLabels`；
- 其余提示、按钮文字、校验错误文案、管理端文案，以及 CSV 表头（`CSV_HEADERS`）。

校验数量等规则也在 `COPY.form` 中：姓名 `min`/`max`（默认 2/20）、目标 `min`/`max`（默认 1/2）、联系方式 `max`（默认 40）。修改这些数字时，请同步修改 `COPY.form.name.hint`、`COPY.form.goals.pick` 等写死数字的提示文案。提醒方式选项在 `COPY.form.reminder.options`，默认项由 `defaultOption` 指定，必须包含在 `options` 中。

`<head>` 里的 `<title>` 与 `meta description`、`<noscript>` 提示和底栏初始文字是静态 HTML，用于在脚本运行前显示；其中标题会在启动后由脚本接管，底栏文字会按 `COPY.legal` 重新渲染。替换全局名称或声明时，建议同时修改这些静态位置。

替换 `COPY` 时请保留花括号占位符（如 `{name}`、`{ending}`、`{reminder}`、`{max}`、`{min}` 等），不要把 HTML 标签直接写进文案字符串；所有动态内容都会自动转义。

## 报名记录格式

保存到 `localStorage["health_checkin_registrations"]` 的数组元素格式：

```js
{
  id: "HC-2026Q1-4821",   // HC-批次-4位随机数
  name: "昵称",
  team: "生产一班",
  contact: "13800138000", // 选填
  goals: ["50分钟起身法"],
  reminder: "班组群提醒",
  consent: true,
  source: "game",
  ending: "team",
  batch: "2026Q1",
  createdAt: "2026-01-05T01:02:03.000Z",
  from: "poster_qr"        // 可选附加字段；没有 from 参数时为空字符串
}
```

页面不收集身份证号、健康诊断、体检结果或病史等信息；联系方式仅用于活动提醒。同一浏览器重复报名时，会在确认后替换本地原有记录并生成新的报名编号。

本活动为健康教育，不替代医疗建议。报名信息仅用于本次活动管理。
