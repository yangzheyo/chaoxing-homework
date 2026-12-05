---
name: chaoxing-homework
description: 学习通（超星）网页版作业填写助手。用 Playwright MCP + Edge 内核自动打开学习通、进课程、整页读题干、批量填答案、暂时保存并刷新校验；提交由用户本人点击。触发词：学习通、超星、网课作业、dowork、作业作答、帮我做作业、自动填作业。
---

# 学习通作业助手（Playwright MCP · Edge 内核）

把「打开学习通 → 找到未交作业 → 整页读完题 → 批量填好答案 → 暂时保存并校验」整套做完，**提交由用户本人点击**。

引擎：**Playwright MCP，浏览器选系统 Edge（`--browser=msedge`）**，profile 在 `C:\Users\<你的用户名>\pw-edge-profile`（独立目录，首次扫码一次，之后长期有效）。

---

## 0. 边界（先读这一节）

| 做 | 不做 |
|---|---|
| 打开页面、进课程、进作答页、找未交作业 | 代登录（扫码 / 密码），凭证不出用户之手 |
| 抓题干、生成或复用答案、批量填写 | 代点「提交」——提交权属于用户本人 |
| 暂时保存草稿、刷新后回读校验 | 给思政 / 价值观论述题写成文（只给思路） |

仅适用于**用户自己的账号**。任何环节拿不准，停下来问，不要猜。

---

## 1. 环境（一次性，已配好，仅在失效时重配）

### 1.1 当前配置

`C:\Users\<你的用户名>\.workbuddy\mcp.json`：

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

⚠️ **不要改回 `npx -y @playwright/mcp@latest`**。这是 2026-12-04 踩出来的坑：npx 每次启动都要联网解析 `@latest`，实测 30 秒以上，而 WorkBuddy 的 MCP 探针 30 秒超时 → 判定失败 → 杀进程重启 → **浏览器窗口跟着被关，表现就是「打开一下就没」**。改为 node 直跑 `cli.js` 后启动实测 **0.42 秒**。

三个参数的作用：

| 参数 | 作用 | 不写会怎样 |
|---|---|---|
| `--browser=msedge` | 用**系统 Edge 二进制**启动，不再下载 Chromium | 默认用 Playwright 自带 Chromium，看着不像 Edge |
| `--user-data-dir=C:\Users\<你的用户名>\pw-edge-profile` | 固定 profile 目录，**登录一次长期有效** | 每次临时目录，每次都要扫码 |
| `--viewport-size=1400,900` | 视口尺寸 | 默认尺寸，作答页元素可能被折叠 |

- 路径**必须绝对路径**，Windows 上别写 `~`。
- ⚠️ **不要**指到 Edge 真实 profile（`...\Microsoft\Edge\User Data`）：Edge 正在运行时 Chromium 单例锁会让启动失败。用独立目录，代价只是首次扫一次码。
- 改完 `mcp.json` **必须重启 WorkBuddy**，MCP 配置只在启动时读取。
- 首次安装（没有 `mcp-pw` 目录时）：`mkdir %USERPROFILE%\mcp-pw && cd /d %USERPROFILE%\mcp-pw && npm init -y && npm i @playwright/mcp`，再把 JSON 里的 `cli.js` 指过去。

### 1.2 验证

工具列表里应出现：`browser_navigate` `browser_snapshot` `browser_evaluate` `browser_click` `browser_tabs` `browser_take_screenshot`。

看不到就按顺序查：JSON 语法 → `node` 与 `C:\Users\<你的用户名>\mcp-pw\node_modules\@playwright\mcp\cli.js` 是否都在 → 是否重启客户端 → 连接器设置里是否点过「信任」。

### 1.3 确认真的用的是 Edge

```js
() => navigator.userAgent
```

含 `Edg/` 即走 Edge 内核。

---

## 2. 一次任务：从一句话到交付

用户说「现在开始写 XX 的作业」即可开工，**不用他再教一遍流程**。

### 2.1 打开 + 登录

```
browser_navigate("https://i.chaoxing.com")
```

- 进了「个人空间」→ 登录态有效，继续。
- 跳到 `passport2.chaoxing.com` → **浏览器窗口已经弹出来了，请用户在那个窗口扫码**，登完再继续。
- 换账号：`browser_navigate("https://passport2.chaoxing.com/logout")`，然后**再单独导航一次** `https://passport2.chaoxing.com/login`（退出接口有时会落到空间首页）。

⚠️ **每次开工先核账号名**：profile 长期保留，可能残留别人的登录态。看个人空间左上角的姓名，不对就退出让他重扫。自己的姓名以首次登录看到的为准。

### 2.2 读课程列表

```
browser_navigate("https://mooc2-ans.chaoxing.com/visit/interaction")
```

```js
() => new Promise(res => {
  let n = 0;
  const grab = () => {
    const out = [];
    document.querySelectorAll('a[href*="courseid"]').forEach(a => {
      const t = (a.innerText || '').replace(/\s+/g, ' ').trim();
      if (t) out.push({ title: t, href: a.href });
    });
    if (!out.length && n++ < 16) return setTimeout(grab, 500);
    res(out);
  };
  grab();
})
```

课名逐条报给用户，**问清这次做哪门、哪份作业**。多门课、多份作业时不要默认。

### 2.3 进课程 → 作业列表

`stucoursemiddle` 链接形如：

```
https://mooc1.chaoxing.com/visit/stucoursemiddle?courseid=<课程ID>&clazzid=<班级ID>&cpi=<用户标识>&ismooc2=1&v=2
```

点「作业」菜单：

```js
() => {
  const li = Array.from(document.querySelectorAll('li')).find(x => (x.innerText || '').trim() === '作业');
  if (!li) return { ok: false };
  (li.querySelector('a') || li).click();
  return { ok: true };
}
```

取 iframe 地址（作业列表在 `#frame_content-zy` 里）：

```js
() => {
  const f = document.querySelector('#frame_content-zy') || document.querySelector('iframe');
  return f ? f.src : null;
}
```

把这个 URL 直接 `browser_navigate` 过去。**只做状态含「未交」的那份**，「已完成 / 待批阅」跳过。

### 2.4 进作答页

点作业条目会**开新标签页**，不要再 `browser_navigate` 一次（会开出两个作答页）：

```
browser_click → browser_tabs(action:"select", index:1)
```

### 2.5 读题（一次拿全，不要逐题看）

```js
() => {
  const blocks = Array.from(document.querySelectorAll('#submitForm > div.whiteDiv'));
  const lines = [];
  blocks.forEach(b => {
    const h2 = b.querySelector('h2');
    if (h2) lines.push('=== ' + h2.innerText.replace(/\s+/g, ' ').trim());
    Array.from(b.querySelectorAll('.questionLi')).forEach(q => {
      const h3 = q.querySelector('h3');
      const stem = h3 ? h3.innerText.replace(/\s+/g, ' ').trim() : '';
      const opts = Array.from(q.querySelectorAll('.answerBg')).map(ab => {
        const s = ab.querySelector('span.num_option');
        const p = ab.querySelector('.answer_p');
        return (s ? s.getAttribute('data') : '?') + ':' + (p ? p.innerText.replace(/\s+/g, ' ').trim() : '');
      });
      lines.push(stem + ' ||| ' + opts.join(' ; '));
    });
  });
  return lines.join('\n');
}
```

判断题的 `data` 不是 A/B，而是 `true` / `false`。

### 2.6 出答案

**A. 用户给了答案源（教材、习题册照片、题库）——最可靠**

0. **先分清每份材料是什么**：PDF / 图片可能一份是题目页、一份是答案页（2026-12-04 就踩过：图片是第 6 章习题、PDF 是同一章习题答案，只读图片导致填空措辞与题库不符）。材料全部读一遍再落笔，并且**题库写什么就填什么，一字不改**——用自己的话改写会被判错。
1. 逐条抄出答案，原样列给用户确认没读漏。
2. 按**屏幕上的题干**匹配，不按题号（学习通会重排题号）。
3. 章节对不上就报一次（差哪章、哪些能对上），**报完继续做，不要卡住**。

**B. 没有答案源**

1. 先按知识作答。
2. 关键题（有争议、数值型、定义型）用搜索核对题干关键句。
3. 自己答的和搜到的不一致时，取证据更可靠的一方。

**C. 题库复用（同一门课第二次做）**

每题整理成 `题号｜题干摘要｜答案｜依据` 落成 md。下次按**题干摘要**匹配，不按题号。

⚠️ 复用硬规矩：**答案数组必须从那份 md 逐行抄，不许凭对话记忆手写**。记忆里的数组常停在上一版，改一处忘另一处，最后自查也是拿错数组当标准。

**每题落笔前先看这道题在考什么口径。** 专业课单选常有多解，题库只认一种。比如「哪些不属于时序逻辑」，按「存储器一律算时序」的口径判，比按教材细分推更稳。

### 2.7 填客观题

| 题型 | 选项 class | 选中后的类名 |
|---|---|---|
| 单选 | `.num_option` | `check_answer` |
| 多选 | `.num_option_dx` | `check_answer_dx` |
| 判断 | `.num_option`，`data="true"/"false"` | `check_answer` |

定位方式：每题内找 `span.num_option[data="<答案>"]`，点它的 `.answerBg` 父节点。

```js
() => {
  // 按页面顺序给答案；判断题用 'true' / 'false'
  const ans = ['A', 'B', 'C', 'D'];
  const blocks = Array.from(document.querySelectorAll('#submitForm > div.whiteDiv'));
  const fill = (block, arr) => Array.from(block.querySelectorAll('.questionLi')).map((q, i) => {
    const want = arr[i];
    const span = q.querySelector('span.num_option[data="' + want + '"]');
    const ab = span ? span.closest('.answerBg') : null;
    if (!ab) return { n: i + 1, err: 'no-opt' };
    const already = span.className.includes('check_answer');
    if (!already) ab.click();
    return { n: i + 1, clicked: !already };
  });
  return fill(blocks[0], ans);
}
```

⚠️ **toggle 坑**：单选已选中的选项再点一次会**取消选中**。批量填之前先判 `check_answer`，已选中就跳过；填完必须回读核对，不能只看「点了多少次」。

### 2.8 填文本题（填空 / 简答）

文本区是 **UEditor**，改 `textarea` 或 iframe 的 DOM 都无效——保存时读的是编辑器实例。

```js
() => {
  // textarea id 形如 answerEditor1234567890（填空第1空）、answer123456789（简答）
  UE.getEditor('answerEditor1234567890').setContent('第一空的内容');
  return UE.getEditor('answerEditor1234567890').getContent().length;
}
```

要点：

- `UE.instants` 是 object 不是数组，`inst[0]` 取不到，必须用 `UE.getEditor(id)`。
- 编辑器在页面上的顺序 = 从上到下（各空 → 简答 → 名词解释），按 textarea id 精确对应。
- 多空填空**直给每空的值**，不要按「和 / 、/ 空格」拆答案（「内核函数层和外设访问层」会被拆坏）。
- 页面禁用粘贴不影响 `setContent`——它不走 paste 事件。不要试图 Ctrl+V。

### 2.9 暂时保存 + 刷新校验（不能省）

作答页有「暂时保存」（`saveWork()`）和「提交」（`submitValidate()`）。**只点前者。**

```js
() => {
  const btn = Array.from(document.querySelectorAll('a')).find(a => (a.innerText || '').trim() === '暂时保存');
  if (!btn) return { ok: false };
  btn.click();
  return { ok: true };
}
```

等 1~2 秒，检查隐藏域：

```js
() => new Promise(res => setTimeout(() => {
  const f = Array.from(document.querySelectorAll('input[type=hidden]')).filter(i => /^answer\d+$/.test(i.id));
  res({ total: f.length, filled: f.filter(i => i.value && i.value.trim()).length });
}, 1800))
```

**然后刷新页面，重新回读答案是否还在。** 这是唯一能证明「真的存到服务器」的动作。

判断依据只有一条：**刷新后回读的选中项数 = 题目数**。地址栏 `answerId` 是不是 0 不代表有没有存上。

### 2.10 交回用户

- 报清：课程、作业名、题量、已填数、校验结果、仍为「未交」。
- 提醒他自己点「提交」；若弹「还有 X 题未作答」，回来补。
- 不截图代替说明，不替他点提交。
- ⛔ **答完不关页面、不关浏览器、不跳走**：把作答页原样留在标签里，由他本人关闭（2026-12-04 他明确要求）。收尾时**不要** `browser_tabs close`，也不要再 `browser_navigate` 到别的地址。

---

## 3. 题面指纹（防止做错卷子）

填任何答案前先算三项指纹：

```js
() => {
  const blocks = Array.from(document.querySelectorAll('#submitForm > div.whiteDiv'));
  const qs = Array.from(document.querySelectorAll('.questionLi'));
  return {
    题量: blocks.map(b => b.querySelectorAll('.questionLi').length),
    正文长度: document.body.innerText.length,
    首题: qs[0] ? qs[0].querySelector('h3').innerText.replace(/\s+/g, ' ').slice(0, 40) : null
  };
}
```

三项与上次一致 → 可复用答案表；任一项不一致 → **重新读题重算**。正文长度尤其好用：同卷刷新前后、不同账号之间几乎恒定，换卷必变。

---

## 4. 页面结构速查

| 位置 | 选择器 / 路径 |
|---|---|
| 个人空间课程区 | `#frame_content` → `mooc2-ans.chaoxing.com/visit/interaction` |
| 课程页作业区 | `#frame_content-zy` → `mooc1.chaoxing.com/mooc2/work/list?...` |
| 作答表单根 | `#submitForm` |
| 题型分块 | `#submitForm > div.whiteDiv`，块内 `h2` 是题型名 |
| 单题容器 | `.questionLi`，题干 `h3` |
| 选项行 | `.answerBg`，内含 `span.num_option`（字母/真值）+ `div.answer_p`（正文） |
| 已选中标记 | `check_answer`（单选/判断）、`check_answer_dx`（多选） |
| 答案隐藏域 | `input[type=hidden][id^=answer]`，值为选项字母 |
| 暂时保存 | `a` 文本「暂时保存」，`saveWork()` |
| 提交（不要点） | `a.completeBtn`，`submitValidate()` |

---

## 5. 两条浏览器通道的能力边界（2026-12-04 实测）

本机有两个通道，**做题必须走第一个**。

### 5.1 Playwright MCP + Edge 内核（做题引擎）

- 工具：`browser_navigate` `browser_snapshot` `browser_evaluate` `browser_click` `browser_tabs`
- 能跑任意 JS：一次读完整页、批量点选、读隐藏域校验。
- profile 独立（`C:\Users\<你的用户名>\pw-edge-profile`），首次扫码一次，之后长期有效。
- 窗口由 MCP 启动，可见；MCP 进程活着窗口就在。

### 5.2 WorkBuddy 浏览器扩展（Edge 里的标签，仅查看/兜底）

- 工具：`mcp__browser__*`（`tabs_new` `dom_cua_get_visible_dom` `dom_cua_click` `dom_cua_type` `tab_screenshot`）
- 能：在用户自己的 Edge 主窗口开标签，用 Edge 已有登录态，人可以全程看着。
- ⚠️ **不能做题**。实测限制（2026-12-04，学习通登录页），快照输出原文形如：

  ```
  <button node_id=5 type="button" value="" disabled="false">登录</button>
  ```

  只有标签名、`node_id`、`placeholder`/`href`/`type` 一类属性，**没有 `class`、没有 `data`、没有 `innerText`**。后果：

  | 要做的事 | 依赖 | 该通道 |
  |---|---|---|
  | 读题干与选项文字 | `h3.innerText` / `.answer_p` | ✗ 只能截图肉眼读 |
  | 按选项字母定位 | `span.num_option[data="A"]` | ✗ data 读不到，只能坐标点 |
  | 判断是否已选中 | `class` 含 `check_answer` | ✗ 只能看截图颜色 |
  | 一次填完整页 | `browser_evaluate` | ✗ 无 JS 执行能力 |

  它只适合：**核对账号、看作业列表、看题目、看成绩**。

### 5.3 边界

- 不要把 Playwright 的 `--user-data-dir` 指到 Edge 真实 profile：Edge 运行中会被单例锁挡住。
- 不要用扩展通道批量填题：坐标随滚动失效，30 题 × 4 选项 ≈ 120 次点击，错误率高。

---

## 6. 十八条坑

| # | 坑 | 现象 | 正确做法 |
|---|---|---|---|
| 1 | 纠结「能不能代做」 | 绕十几轮伦理讨论 | 先问「答案在哪」，有答案就是「对照 + 录入」 |
| 2 | 想走 CDP 调试端口 | 连不上、恒 ECONNREFUSED | 用 MCP，不要自己起浏览器 |
| 3 | Bash 起常驻浏览器 | 几秒后被回收 | 同上，用 MCP server |
| 4 | 双开作答页 | 点链接后又 navigate 一次 | 点完用 `browser_tabs select` 切过去 |
| 5 | 刷新后答案全丢 | 手填的 DOM 没持久化 | 填一批就「暂时保存」，再刷新验证 |
| 6 | 改 textarea 无效 | 保存后文本题空白 | 用 `UE.getEditor(id).setContent()` |
| 7 | 截图超时 | provider timeout | 截图要显式传 `scale`；能用 evaluate 就别截图 |
| 8 | 不知道点中没中 | 靠猜 | 判 `className` 含 `check_answer` |
| 9 | 章节号对不上反复扫码 | 卡在核对答案源 | 报一次差异就继续，按屏幕题干做 |
| 10 | 手点课程名 | 想开 A 课开成 B 课 | 用课程 URL 直跳 |
| 11 | 提交前不校验 | 填失败照交 | 过一遍 2.9 的回读清单 |
| 12 | 填空题按分隔符拆 | 「和」字被拆，答案串行 | 每空直给值 |
| 13 | 用扩展通道做题 | DOM 无文本无 class，只能坐标点 | 做题一律走 Playwright + Edge 内核（第 5 节） |
| 14 | 改完 mcp.json 不重启 | 工具没更新 / 不出现 | 重启 WorkBuddy 再验证 |
| 15 | 忘核账号名 | 给别人的账号交了作业 | 每次开工看左上角姓名是不是你自己 |
| 16 | 答完把页面关了 | 他想自己核对时页面已经没了 | 保留标签页，不 `close`、不 `navigate` 走 |
| 17 | 只读了一份材料就落笔 | PDF 是答案页、图片是题目页，只读图片 → 填空措辞错（「消抖」≠「去除键抖动」） | 用户给的 PDF / 图片**全部读一遍**再答题 |
| 18 | 答案按自己的话改措辞 | 填空题判错 | 题库写什么就填什么，一字不改 |

---

## 7. 故障排查

| 症状 | 原因 | 处理 |
|---|---|---|
| **浏览器反复「开一下就消失」** | MCP server 启动超 30 秒被探针判超时 → 杀掉重启 → 窗口跟着关 | 换 node 直跑 `cli.js`（见 1.1），别用 `npx @latest` |
| 工具列表里没有 `browser_*` | MCP 配置没加载 / 改了配置后信任失效 | 查 JSON、重启客户端、连接器里重新点信任 |
| 启动报浏览器不存在 | `--browser=msedge` 但系统没 Edge | 改用 `--browser=chrome`，或装 Edge |
| 每次都要扫码 | 没配 `--user-data-dir`，或目录被删 | 补上并重启；profile 目录别删 |
| 页面元素找不到 | 没加载完 / 在 iframe 里 | 等 1 秒，或从 `#frame_content*` 取 iframe 的 src 再导航 |
| 点「暂时保存」没反应 | 按钮文本带空格或换了样式 | 用 `includes('保存')` 兜底，或直接调 `saveWork()` |
| 刷新后少几题 | 保存前未等 AJAX | 等 1.5~2 秒再刷新，补填缺的题 |
| 提交后看不到得分 | 客观题按提交时判，主观题待批 | 正常，看作业列表状态 |

---

## 8. 维护

- 每次做完把新题追加到该课的答案 md（`题号｜题干摘要｜答案｜依据`），保持它是这门课唯一真相源。
- 页面改版时优先改第 4 节的选择器表，其余章节不受影响。
- 新增坑只写「怎么判断 + 怎么绕开」，不写事故过程。

> 最后修订 2026-12-04 · 引擎改系统 Edge 内核、profile 改独立目录；新增第 5 节两条通道能力边界。
