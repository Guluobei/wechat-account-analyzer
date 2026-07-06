# 数据输入子模块（data-input）

> **职责：** 接收用户原始输入，采集并归一化为统一内容清单。只负责采集和归一化，不做分析。
> **被调用阶段：** Step 2 数据采集

---

> **重要提醒（第 3 行显著标注）：**
>
> **微信链接无法用 WebFetch 抓取，必须用 browser 工具。**
>
> WebFetch 对 `mp.weixin.qq.com` 域名的请求会被微信反爬机制拦截，返回空白页面或验证码页面。所有微信文章的抓取必须通过 browser 工具（agent-browser skill）执行，模拟真实浏览器行为。

---

## 一、4 种输入方式

| 方式 | 说明 | 适用场景 | 适用模式 |
|------|------|---------|---------|
| 文章链接批量抓取 | 用户提供 `mp.weixin.qq.com/s/xxx` 链接列表，用 browser 工具逐篇抓取 | 自有 + 竞品 | A / B |
| 粘贴文本内容 | 用户直接粘贴文章正文、标题列表 | 自有 + 竞品 | A / B |
| 后台导出数据 | 用户上传 Excel/CSV（文章列表、阅读量、点赞等） | 仅自有 | A |
| 公众号名称/ID 搜索 | 通过 browser 工具搜索公众号主页，获取近期文章列表 | 自有 + 竞品 | A / B |

**输入方式选择逻辑：**
1. 优先询问用户是否有后台导出数据（Excel/CSV），有则同时使用方式 3 + 方式 1/2。
2. 无后台数据时，询问用户能提供文章链接还是直接粘贴文本。
3. 竞品模式下，若用户仅提供公众号名称，先用方式 4 搜索获取文章列表，再转入方式 1 抓取。

---

## 二、CSS 选择器表

微信文章页面的 DOM 结构稳定，以下选择器经实测可靠：

| 数据项 | CSS 选择器 | 提取方式 | 说明 |
|--------|-----------|---------|------|
| 文章标题 | `#activity-name` | `innerText` | 去除首尾空白 |
| 公众号名称 | `#js_name` | `innerText` | 去除首尾空白 |
| 发布时间 | `#publish_time` | `innerText` 或 `content` 属性 | 格式如"2026-07-06 20:00" |
| 文章正文 | `#js_content` | `innerText` | 包含全部正文文本 |
| 文章摘要 | `.rich_media_meta_text` | `innerText` | 部分文章有摘要 |
| 作者信息 | `#js_author_name` | `innerText` | 部分文章显示作者 |
| 封面图 | `meta[property="og:image"]` | `content` 属性 | 文章封面图 URL |

---

## 三、4 步抓取流程（单篇文章）

对每一篇微信文章链接，执行以下 4 步：

### Step 1：navigate

使用 browser 工具的 navigate 功能，打开文章链接：

```
browser_navigate(url="https://mp.weixin.qq.com/s/xxxxx")
```

- 等待页面完全加载（等待 `#js_content` 元素出现）。
- 若页面跳转到验证码页面，进入错误处理流程（见第六节）。

### Step 2：snapshot

使用 browser 工具的 snapshot 功能，确认页面已正确加载：

```
browser_snapshot()
```

- 检查快照中是否包含 `#activity-name`（标题）和 `#js_content`（正文）。
- 若缺失，说明页面未加载完成或被拦截，重试一次后仍失败则记录为抓取失败。

### Step 3：browser_evaluate 提取 #js_content 完整正文

使用 browser 工具的 `browser_evaluate` 功能，执行以下 JavaScript 代码提取结构化数据：

```javascript
(() => {
  const title = (document.querySelector('#activity-name')?.innerText || '').trim();
  const accountName = (document.querySelector('#js_name')?.innerText || '').trim();
  const publishTime = (document.querySelector('#publish_time')?.innerText || '').trim();
  const content = (document.querySelector('#js_content')?.innerText || '').trim();

  // 统计多媒体元素
  const images = document.querySelectorAll('#js_content img').length;
  const videos = document.querySelectorAll('#js_content video').length;
  const gifs = document.querySelectorAll('#js_content img[data-src*=".gif"], #js_content img[src*=".gif"]').length;

  // 提取小标题（用于段落结构分析）
  const headings = Array.from(document.querySelectorAll('#js_content h1, #js_content h2, #js_content h3, #js_content section[data-role="title"]'))
    .map(h => h.innerText.trim())
    .filter(t => t.length > 0);

  // 字数统计
  const wordCount = content.replace(/\s/g, '').length;

  // 段落统计
  const paragraphs = content.split('\n').filter(p => p.trim().length > 0).length;

  return {
    title,
    accountName,
    publishTime,
    content,
    wordCount,
    paragraphs,
    media: { images, videos, gifs },
    headings
  };
})()
```

**提取说明：**
- `#activity-name`：文章标题，去除首尾空白后使用。
- `#js_name`：公众号名称。
- `#publish_time`：发布时间，格式通常为"2026-07-06"或"2026-07-06 20:00"。
- `#js_content`：文章正文，使用 `innerText` 获取完整正文（包含换行符，便于后续段落分析）。
- 多媒体统计：分别统计图片、视频、GIF 数量，供正文结构分析使用。
- 小标题提取：提取 h1/h2/h3 及 section 标题，用于段落结构分析。

### Step 4：格式化

将提取结果格式化为统一的内容清单条目：

```json
{
  "id": "ART-001",
  "url": "https://mp.weixin.qq.com/s/xxxxx",
  "title": "文章标题",
  "accountName": "公众号名称",
  "publishTime": "2026-07-06 20:00",
  "content": "完整正文文本...",
  "wordCount": 2580,
  "paragraphs": 15,
  "media": {
    "images": 8,
    "videos": 1,
    "gifs": 2
  },
  "headings": ["小标题1", "小标题2", "小标题3"],
  "interactions": null,
  "source": "browser_scrape",
  "scrapeStatus": "success"
}
```

若该篇文章有后台互动数据，后续在合并阶段填入 `interactions` 字段：

```json
"interactions": {
  "reads": 15200,
  "likes": 320,
  "wow": 85,
  "comments": 42,
  "completeness": 0.42
}
```

---

## 四、批量抓取策略

| 文章数量 | 策略 | 说明 |
|---------|------|------|
| 5 篇以下 | 串行抓取 | 逐篇 navigate → snapshot → evaluate → 格式化，无并发 |
| 5-15 篇 | 分批抓取 | 每批 5 篇，批间间隔 3-5 秒，避免触发频率限制 |
| 15 篇以上 | 建议粘贴文本 | 建议用户直接粘贴文章正文，或提供后台导出 Excel，减少抓取压力 |

**串行抓取流程（5 篇以下）：**
```
for each url in urls:
    navigate(url)
    snapshot()  # 确认加载
    result = browser_evaluate(javascript_code)
    format(result) → content-list entry
    间隔 2 秒
```

**分批抓取流程（5-15 篇）：**
```
batches = split(urls, batch_size=5)
for each batch in batches:
    for each url in batch:
        navigate(url) → snapshot() → evaluate() → format()
    间隔 3-5 秒（批间）
```

**15 篇以上建议粘贴文本的话术：**
> 你提供了 N 篇文章链接，数量较多。逐篇抓取可能需要较长时间且可能触发微信访问限制。建议：
> 1. 如果你有后台导出的 Excel/CSV（含标题、正文、阅读量等），请上传，我可以直接解析，效率更高。
> 2. 或者请粘贴最核心的 15-30 篇文章的正文文本。
> 3. 如果你希望逐篇抓取，我将继续，但预计需要 X 分钟。

---

## 五、3 级输入门槛

| 级别 | 最低输入 | 可输出内容 | 不可输出（标注数据局限） |
|------|---------|-----------|----------------------|
| 初步诊断 | 5 篇文章链接 或 等量文本 | 内容质量 + 定位初评 | 互动趋势、完读率、爆文率 |
| 标准诊断 | 15 篇文章链接 + 30 天后台数据 | 全维度分析，含互动趋势 | 竞品对标、行业基准对比 |
| 完整诊断 | 30 篇文章 + 90 天后台数据 + 竞品账号 | 全维度 + 竞品对标 + 行业基准 | 无 |

**门槛判定规则：**
- 文章数量以成功抓取/解析的篇数为准，失败的不计入。
- 后台数据需包含至少阅读量字段才算有效；仅有标题列表不算后台数据。
- 达到哪一级就按哪一级输出，未达更高级别时在诊断依据卡中明确标注"数据局限"。
- 编排器在 Step 2 完成后必须告知用户当前达到的诊断级别。

---

## 六、降级策略

当某种输入方式不可用时，按以下策略降级：

### 降级场景 1：后台数据缺失

```
触发条件：用户未提供后台导出数据，或提供的数据不含互动字段
降级动作：
  - 跳过 analysis-performance 的互动数据分析部分
  - 仅基于发布时间分析发布节奏（频率/时间/稳定性/断更）
  - 在诊断依据卡标注"互动数据不足，建议补充后台导出"
  - 互动相关评分项标注为"数据不足，权重重分配"
用户提示："未提供后台数据，互动趋势/完读率/爆文率等指标无法分析，报告将标注数据局限"
```

### 降级场景 2：链接抓取失败

```
触发条件：browser 抓取单篇链接失败（验证码/文章已删/网络超时）
降级动作：
  - 记录失败链接和失败原因
  - 请求用户粘贴该文章文本
  - 若失败比例超过 40%，提示用户改用粘贴文本方式
用户提示："链接 X 访问失败（原因：xxx），请手动粘贴该文章正文"
```

### 降级场景 3：微信验证码拦截

```
触发条件：browser navigate 后页面跳转到验证码页面
降级动作：
  - 提示用户在 browser 中手动完成验证
  - 等待用户确认完成后重试
  - 若 3 次重试仍失败，降级为粘贴文本方式
用户提示："检测到微信验证码拦截，请在 browser 中手动完成验证，完成后告知我继续"
```

### 降级场景 4：竞品账号无法搜索

```
触发条件：通过公众号名称搜索无法定位到竞品主页
降级动作：
  - 请求用户提供竞品文章链接
  - 若用户无法提供链接，请求用户粘贴竞品文章文本
用户提示："无法通过搜索定位竞品账号主页，请提供该竞品公众号的 5-15 篇文章链接"
```

### 降级场景 5：browser 工具不可用

```
触发条件：browser 工具无法调用或持续报错
降级动作：
  - 降级为仅支持文本粘贴输入
  - 不支持链接抓取和公众号搜索
用户提示："browser 工具当前不可用，请直接粘贴文章正文内容进行分析"
```

---

## 七、渐进式采集流程

```
Step 1: 接收用户输入，判断输入完整度
        ├── < 5 篇 → 请求补充，不启动分析
        ├── ≥ 5 篇 → 达到初步诊断门槛
        └── ≥ 15 篇 + 后台数据 → 达到标准诊断门槛
        ↓
Step 2: 达到初步诊断门槛 → 立即启动内容质量分析，输出初评
        （不等用户补充全部数据，先基于现有数据分析）
        ↓
Step 3: 询问用户是否补充更多数据
        ├── 补充 → 合并新旧数据，重新执行分析
        │        （新增文章追加到 content-list，新增后台数据合并到 interactions）
        └── 不补充 → 进入诊断引擎，基于现有数据出完整报告
                    （在诊断依据卡标注数据局限）
```

**合并规则：**
- 新增文章：追加到 content-list.json，ID 续编（ART-016, ART-017...）。
- 新增后台数据：按标题或 URL 匹配已有文章，合并 interactions 字段；无法匹配的单独列出。
- 重新分析：合并后重新调用三个分析子模块，覆盖之前的分析结果。

---

## 八、内容清单输出格式

采集完成后，编排器将结果写入 `/data/user/work/wechat-account-analyzer/data/content-list.json`：

```json
{
  "meta": {
    "accountName": "公众号名称",
    "accountId": "gh_xxxx",
    "mode": "self_diagnosis | competitor_analysis",
    "scrapeDate": "2026-07-06",
    "articleCount": 15,
    "hasBackendData": true,
    "diagnosisLevel": "standard",
    "dataLimitations": []
  },
  "articles": [
    {
      "id": "ART-001",
      "url": "https://mp.weixin.qq.com/s/xxxxx",
      "title": "文章标题",
      "accountName": "公众号名称",
      "publishTime": "2026-07-06 20:00",
      "content": "完整正文...",
      "wordCount": 2580,
      "paragraphs": 15,
      "media": { "images": 8, "videos": 1, "gifs": 2 },
      "headings": ["小标题1", "小标题2"],
      "interactions": {
        "reads": 15200,
        "likes": 320,
        "wow": 85,
        "comments": 42,
        "completeness": 0.42
      },
      "source": "browser_scrape | text_paste | backend_export",
      "scrapeStatus": "success | failed"
    }
  ],
  "failedUrls": [
    { "url": "https://...", "reason": "验证码拦截" }
  ]
}
```

此文件供后续三个分析子模块读取使用。
