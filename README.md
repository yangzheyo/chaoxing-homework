# 学习通作业助手 · Skill 包

一个基于 **Playwright MCP + 系统 Edge 内核** 的学习通（超星）作业自动化 skill：打开课程 → 找到未交作业 → 整页读题 → 批量填答案 → 暂时保存 → 刷新校验。

**提交永远由你自己点。** 本包不含任何账号、密码、学校或课程信息。

---

## 包里有什么

```
chaoxing-homework/
└── SKILL.md            ← 全部内容（安装 + 任务流程 + 选择器 + 18 条坑 + 排障）
mcp-playwright.json     ← MCP 配置示例，可直接合并进你的客户端
README.md               ← 你正在看的这份
LICENSE                 ← MIT
```

没有脚本、没有可执行文件。

---

## 一、装之前先确认

```bash
node -v      # 需要 18 或更高
```

浏览器用**系统自带的 Edge**（Windows 10/11 默认就有），**不需要**再下载 Chromium。

---

## 二、装浏览器自动化包

不要用 `npx -y @playwright/mcp@latest` 直接跑 —— 它每次启动都要联网解析 `@latest`，实测 30 秒以上；WorkBuddy 的 MCP 探针 30 秒超时，会判定失败、杀进程重启，表现就是**浏览器窗口「打开一下就没」**。

改为装到固定目录、用 `node` 直跑：

```bash
mkdir %USERPROFILE%\mcp-pw
cd /d %USERPROFILE%\mcp-pw
npm init -y
npm i @playwright/mcp
```

装完 `cli.js` 在 `%USERPROFILE%\mcp-pw\node_modules\@playwright\mcp\cli.js`。

---

## 三、装这个 skill

### 方式 A：作为 skill 使用（推荐，支持自动触发）

把 `chaoxing-homework` 整个文件夹放进你的 skill 目录：

| 客户端 | 用户级 skill 目录 |
|---|---|
| WorkBuddy | `~/.workbuddy/skills/` |
| Claude Code | `~/.claude/skills/` |

放好后重启客户端。之后说「帮我做学习通的作业」就会自动加载。

### 方式 B：只当手册看

不装 skill，直接打开 `SKILL.md`，把里面的步骤和代码块交给任意支持 MCP 的助手执行。

---

## 四、配 MCP（必做）

把 `mcp-playwright.json` 的内容合并进你的 MCP 配置文件，或直接抄下面这段：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "node",
      "args": [
        "C:\\Users\\<你的用户名>\\mcp-pw\\node_modules\\@playwright\\mcp\\cli.js",
        "--browser=msedge",
        "--user-data-dir=C:\\Users\\<你的用户名>\\pw-edge-profile",
        "--viewport-size=1400,900"
      ]
    }
  }
}
```

配置文件位置：

- WorkBuddy：`C:\Users\<你的用户名>\.workbuddy\mcp.json`
- Claude Desktop：`claude_desktop_config.json`

两个参数是重点：

- `--user-data-dir`：固定 profile 目录，**扫码登录一次长期有效**。不写，每次任务都要重新扫码。
- `--browser=msedge`：用系统 Edge 启动，不下载 Chromium。

⚠️ 路径必须写**绝对路径**。写 `~` 在 Windows 上不会展开，会建出一个名叫 `~` 的目录，登录态照样丢。

⚠️ **不要**把 `--user-data-dir` 指到 Edge 的真实 profile（`...\Microsoft\Edge\User Data`）：Edge 正在运行时 Chromium 单例锁会让启动失败。用独立目录，代价只是首次扫一次码。

改完配置**重启客户端**（或到连接器设置里点「信任」），否则工具不出现。

---

## 五、验证装好了

让助手列一下可用工具，能看到这些就成功：

```
browser_navigate   browser_snapshot   browser_evaluate
browser_click      browser_tabs       browser_take_screenshot
```

再在页面里跑一句 `() => navigator.userAgent`，含 `Edg/` 即确认走的是 Edge 内核。

看不到工具 → JSON 语法错、`cli.js` 路径不对，或客户端没重启。

---

## 六、第一次任务怎么开始

直接对助手说：

```
帮我做学习通的作业，课程是《XXX》，今天做第二次课后作业
```

然后按提示扫码登录即可。助手会自己完成：读课程列表 → 进作业 → 抓题 → 填答案 → 暂时保存 → 刷新校验，最后把作答页留着让你核对。

**最后一步「提交」要你自己点。**

---

## 七、边界

| 做 | 不做 |
|---|---|
| 打开页面、进课程、抓题、填答案 | 代你登录（凭证不出你手） |
| 保存草稿、刷新校验 | 代你点提交 |
| 客观题给答案 | 思政/价值观论述题写成文（只给思路） |

仅限用于**你自己的账号**。把它用在别人的账号上属于越权，也与本包设计意图无关。

---

## 八、常见问题

**Q：每次都要扫码？**
没配 `--user-data-dir`，或配置改了没重启，或 profile 目录被删。

**Q：浏览器「打开一下就消失」？**
MCP server 启动被探针判超时杀掉。别用 `npx @latest`，改 `node` 直跑 `cli.js`（见第二、四节）。

**Q：报找不到浏览器？**
系统没有 Edge。装 Edge，或把 `--browser=msedge` 改成 `--browser=chrome`。

**Q：填完了但刷新后答案没了？**
保存后没有等 AJAX 完成。重新填，点「暂时保存」后等 2 秒再刷新。

**Q：文本题填不进去？**
文本区是 UEditor，必须用 `UE.getEditor(id).setContent()`，改 DOM 无效。

**Q：能不能一次做多门课？**
可以，但每门课做完都要单独保存校验。助手每次都会先问清做哪门、哪份作业。

更多细节、全部选择器与 18 条坑，见 `chaoxing-homework/SKILL.md`。

---

> 2026-12-04 版：引擎从 Playwright 自带 Chromium 改为系统 Edge 内核，MCP 启动改为 node 直跑 `cli.js`（修复「浏览器开一下就消失」）。
