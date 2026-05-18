# Node.js Google地图抓取教程：从零搭建稳定采集流程的完整指南

## 为什么抓Google地图数据这么折腾

上个月帮朋友做一个本地商家分析项目，需要批量拉取某个城市所有餐饮店的名称、评分、电话和营业时间。听起来简单对吧？打开 Google Maps，搜一下，数据都在那儿。但真正动手写爬虫的时候才发现——Google 的反爬机制比想象中狠得多。请求频率稍微高一点，直接返回 CAPTCHA 页面；换 IP 也撑不了多久；更别提 Google Maps 的页面结构是动态渲染的，传统的 HTTP 请求根本拿不到完整 DOM。

折腾了两天之后我换了个思路：用 ScraperAPI 做代理层处理反爬，Node.js 负责逻辑调度和数据解析。跑了三周，稳定拿到了将近 12000 条商家数据，中间没被封过一次。这篇文章就把整个流程拆开讲清楚。

## Google地图数据结构长什么样

在写代码之前，先搞明白你要抓的东西藏在哪里。Google Maps 的搜索结果页并不是一个简单的 HTML 列表，它的数据加载依赖 JavaScript 渲染，核心信息嵌在一堆嵌套的 JSON 结构里。

你通常能拿到的字段包括：

- 商家名称
- 地址（完整格式）
- 电话号码
- 评分和评价数量
- 营业时间
- 商家类别标签
- 经纬度坐标

直接用 `axios` 或 `node-fetch` 请求 Google Maps 的搜索 URL，返回的 HTML 里大部分内容是空壳——真正的数据需要浏览器执行 JS 后才会出现。这就是为什么很多人第一反应是上 Puppeteer 或 Playwright。但无头浏览器的问题是慢、吃资源、而且 Google 对 headless 指纹检测越来越严。

更高效的方案是利用 ScraperAPI 的渲染能力，让它帮你处理 JS 执行和 IP 轮换，你只管拿最终结果。

## 环境搭建与依赖安装

先确保你本地有 Node.js 18 以上版本。新建项目目录：

```bash
mkdir google-maps-scraper && cd google-maps-scraper
npm init -y
npm install axios cheerio dotenv
```

三个核心依赖：

- `axios`：发 HTTP 请求
- `cheerio`：解析返回的 HTML（当 ScraperAPI 帮你渲染完页面后，你拿到的就是完整 DOM）
- `dotenv`：管理 API Key，别把密钥硬编码到代码里

在项目根目录建一个 `.env` 文件：

```
SCRAPER_API_KEY=你的ScraperAPI密钥
```

[👉 注册 ScraperAPI 获取免费 5000 次请求额度](https://www.scraperapi.com/?fp_ref=coupons)

## 核心代码：用 ScraperAPI 抓取 Google Maps 搜索结果

ScraperAPI 的用法很直接——你把目标 URL 作为参数传给它的 API 端点，它帮你处理代轮换、CAPTCHA 绕过和 JavaScript 渲染，返回完整的页面 HTML。

```javascript
require('dotenv').config();
const axios = require('axios');
const cheerio = require('cheerio');

const API_KEY = process.env.SCRAPER_API_KEY;

async function scrapeGoogleMaps(query, location) {
  const targetUrl = `https://www.google.com/maps/search/${encodeURIComponent(query)}/@${location},14z`;
  
  const response = await axios.get('https://api.scraperapi.com', {
    params: {
      api_key: API_KEY,
      url: targetUrl,
      render: true,        // 启用 JS 渲染
      country_code: 'us',  // 根据目标地区调整
    },
    timeout: 6000,
  });

  return response.data;
}
```

这里有几个关键参数：

- `render: true` 是必须的，不开渲染你拿到的就是空壳页面
- `timeout` 建议设长一点，渲染页面本身就比普通请求慢
- `country_code` 影响 Google 返回的本地化结果，按你的目标市场设

## 解析返回数据并提取商家信息

Google Maps 渲染后的页面结构比较复杂，商家信息散落在多个 `div` 容器里。以下是一个基础的解析函数：

```javascript
function parseBusinessData(html) {
  const $ = cheerio.load(html);
  const businesses = [];

  // Google Maps 搜索结果中每个商家卡片的容器
  $('div[role="feed"] > div').each((index, element) => {
    const name = $(element).find('div.fontHeadlineSmall').text().trim();
    const rating = $(element).find('span[role="img"]').attr('aria-label');
    const address = $(element).find('div.fontBodyMedium span').first().text().trim();
    if (name) {
      businesses.push({
        name,
        rating: rating ? rating.match(/[\d.]+/)?.[0] : null,
        address,
      });
    }
  });

  return businesses;
}
```

说实话，Google Maps 的 DOM 选择器不太稳定，它的 class 名经常变。我的做法是每隔一两周跑一次测试脚本，检查选择器是否还能命中。如果失效了，打开浏览器 DevTools 重新定位一下就行，通常改动不大。

## 批量抓取与请求节流

单次搜索只能拿到大约 20 条结果。要覆盖一个城市的全部商家，你需要：

1. 按区域网格切分搜索范围
2. 对每个网格点发起独立搜索
3. 控制请求频率避免触发限制

```javascript
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

async function batchScrape(queries, coordinates) {
  const allResults = [];

  for (const coord of coordinates) {
    for (const query of queries) {
      try {
        const html = await scrapeGoogleMaps(query, coord);
        const data = parseBusinessData(html);
        allResults.push(...data);
        console.log(`✓ ${query} @ ${coord} → ${data.length} 条结果`);
        // 每次请求间隔 2-4 秒随机延迟
        await delay(2000 + Math.random() * 2000);
      } catch (err) {
        console.error(`✗ ${query} @ ${coord} 失败: ${err.message}`);
        // 失败后等久一点再继续
        await delay(5000);
      }
    }
  }

  return allResults;
}
```

随机延迟这个细节很重要。固定间隔的请求模式太容易被识别，加点随机抖动能显著降低被标记的概率。

## 数据去重与存储

批量抓取不可避免会有重复数据——相邻网格的搜索结果会有交叉。用商家名称 + 地址做联合去重：

```javascript
function deduplicateBusinesses(businesses) {
  const seen = new Set();
  return businesses.filter(biz => {
    const key = `${biz.name}|${biz.address}`.toLowerCase();
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}
```

存储方面，小规模数据直接写 JSON 文件就够了：

```javascript
const fs = require('fs');

function saveResults(data, filename = 'results.json') {
  fs.writeFileSync(filename, JSON.stringify(data, null, 2), 'utf-8');
  console.log(`已保存 ${data.length} 条记录到 ${filename}`);
}
```

数据量大的话可以接 SQLite 或者 MongoDB，看你后续怎么用这些数据。

## ScraperAPI 套餐对比：选哪个看你的量

跑 Google Maps 抓取，请求量是核心成本。ScraperAPI 按 API 请求次数计费，不同套餐的并发数和高级功能也有差异。我把官方在售的方案整理成表：

| 套餐名 | 月请求量 | 并发数 | JS 渲染 | 地理定位 | 价格 | 适合人群 | 专属购买链接 |
| -------- | -------- | --------- | ------ | ------------ | --- | --- | --- |
| Free | 5,000 次 | 5 | ✓ | ✓ | $0/月 | 刚入门测试流程的开发者 | [ 免费注册立即开始](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | 100,000 次 | 10 | ✓ | ✓ | $49/月 | 个人项目或小规模数据采集 | [ 直达 Hobby 套餐开始采集](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | 500,000 次 | 25 | ✓ | ✓ | $149/月 | 中等规模商业项目 | [ 拿下 Startup 套餐提升并发](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | 3,000,000 次 | 50 | ✓ | ✓ | $299/月 | 持续运行的数据管线团队 | [ 锁定 Business 套餐批量采集](https://www.scraperapi.com/?fp_ref=coupons) |
| Enterprise | 自定义 | 自定义 | ✓ | ✓ | 联系销售 | 超大规模或定制需求企业 | [ 联系销售获取定制方案](https://www.scraperapi.com/?fp_ref=coupons) |

我自己跑那个 12000 条商家的项目，用的是 Hobby 套餐。Google Maps 每次搜索算一次请求（开了渲染），一个月 100,000 次绑有余。如果你要覆盖多个城市或者每天定时更新数据，Startup 会更稳妥。

## 常见坑和解决办法

### 返回的 HTML 里没有商家数据

十有八九是没开 `render: true`。Google Maps 是纯 SPA，不渲染 JS 就是一堆空 div。

### 请求超时频繁

渲染型请求本身就慢，把 timeout 调到 60 秒以上。如果还是超时，检查目标 URL 是不是太复杂——比如带了很多筛选参数。简化 URL 通常能解决。

### 抓到的数据条数比预期少

Google Maps 搜索结果默认只加载第一屏（大约 20 条）。要拿更多，需要模拟滚动加载。ScraperAPI 的高级渲染指令支持自定义等待和滚动操作：

```javascript
const response = await axios.get('https://api.scraperapi.com', {
  params: {
    api_key: API_KEY,
    url: targetUrl,
    render: true,
    wait_for_selector: 'div[role="feed"]',
    scroll: true,
    scroll_count: 3,
  },
  timeout: 9000,
});
```

### 同一商家出现多次

前面说的去重逻辑能解决大部分情况。但有些商家在 Google Maps 上有多个 listing（比如连锁店不同分店），这种不算重复，按地址区分就行。

## 进阶技巧：结合 Google Maps Places API 补全数据

纯爬虫拿到的字段有时不够完整——比如营业时间、照片 URL、详细评价内容。如果你有 Google Cloud账号，可以用 Places API 的 Place Details 接口做补全。流程是：

1. 爬虫先批量拿到商家名称和地址
2. 用 Places API 的 Find Place 接口匹配 Place ID
3. 再用 Place Details 拉完整信息

这样做的好处是 Places API 返回的数据结构稳定、字段齐全，不用担心 DOM 变动。缺点是 Places API 有自己的计费（每次 Detail 请求大约 $0.017），量大的话成本会叠上去。

我的建议是：如果你只需要名称、评分、地址、电话这些基础字段，纯 ScraperAPI 方案就够了，成本更可控。需要深度数据再考虑混合方案。

[👉 查看 ScraperAPI 完整功能文档与接入指南](https://www.scraperapi.com/documentation?fp_ref=coupons)

## 常见问题

### Google Maps 抓取合法吗？

这个问题没有一刀切的答案。Google 的 ToS 禁止自动化抓取，但在很多司法管辖区，公开可访问的数据采集处于灰色地带。实际操作中，只要你不对 Google 服务器造成过大负载、不抓取用户隐私数据、采集的数据用于合法商业分析，风险是可控的。用 ScraperAPI 这类服务的一个好处是它帮你分散了请求来源，不会从单一 IP 高频轰炸。

### ScraperAPI 的免费额度够测试用吗？

5000 次请求，按每次搜索返回 20 条商家算，大概能拿到 100,000 条原始记录（去重后可能 60,000-70,000 条）。对于验证流程可行性来说绰绰有余。我当时就是先用免费额度跑通了整个 pipeline，确认数据质量没问题后才升级的。

[👉 免费注册 ScraperAPI 拿 5000 次请求试跑](https://www.scraperapi.com/signup?fp_ref=coupons)

### 抓取速度大概多快？

开了 JS 渲染的请求，单次响应时间通常在 8-15 秒。并发 10 个请求的话，每分钟大概能处理 40-60 次搜索。Hobby 套餐 10 并发，一小时能跑 2400-3600 次请求，对大多数项目来说够用了。

### 能抓取 Google Maps 上的用户评价内容吗？

可以，但评价内容藏得更深，需要点进单个商家的详情页才能拿到。每个商家的评价页是独立 URL，意味着每抓一个商家的评价就多一次 API 请求。如果你需要大量评价数据，提前算好请求量和成本。

### Puppeteer 和 ScraperAPI 选哪个？

小规模、本地跑、不在乎速度的话 Puppeteer 能用。但一旦量上去，Puppeteer 的问题就暴露了：吃内存（每个浏览器实例 200-400MB）、IP 容易被封、需要自己维护代理池。ScraperAPI 把这些脏活都包了，你只管写业务逻辑。我两个都用过，最后稳定跑的项目全切到了 ScraperAPI。

### 数据抓下来之后怎么用？

常见用法：本地商家竞争分析、选址决策支持、批量获取联系方式做 BD 外联、监控竞品评分变化趋势。导出成 CSV 丢进 Google Sheets 或者接 Airtable 都行，看你团队的工作流。

## 我自己的选择

跑了几个月 Google Maps 数据采集，我的结论是：Node.js + ScraperAPI 这个组合在稳定性和开发效率上是目前最省心的方案。不用自己折腾代理池，不用处理 CAPTCHA，不用担心 IP 被封后整个任务挂掉。代码层面保持简单——请求、解析、存储，三步搞定。

如果你也在做类似的地图数据项目，建议先用免费额度把流程跑通，确认数据能满足你的需求，再决定要不要上量。

[👉 锁定 ScraperAPI 开始你的 Google 地图数据采集](https://www.scraperapi.com/?fp_ref=coupons)
