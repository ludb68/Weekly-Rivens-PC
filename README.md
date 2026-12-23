# 星际战甲 每周裂罅市场（PC）

单文件、零依赖的网页查看器，用来浏览 Digital Extremes 官方的每周裂罅交易数据
（`https://www-static.warframe.com/repos/weeklyRivensPC.json`），可直接托管到 **GitHub Pages**。

## 功能
- 实时拉取 `weeklyRivensPC.json`（直连失败时自动回退到 CORS 代理）
- 按武器名或裂罅类型快速搜索（步枪 / 近战 / 霰弹枪 / 手枪 / 组合枪 / 扎乌 / 空战枪）
- 按 **未洗** / **已洗** 状态筛选
- 按 **人气 / 均价 / 中位价 / 最低 / 最高 / 标准差 / 武器名 / 类型 / 洗练状态** 排序，支持升序与降序
- 表头点击即可切换排序列，再次点击可反转方向（表头显示 ▾ / ▴ 指示）
- 顶部卡片显示：匹配条目数、最高均价、最高交易占比、筛选后的中位均价

## 关于数据格式（务必注意）
官方接口的 `Content-Type` 是 `application/json`，但**内容并不是严格 JSON**，而是 JavaScript
对象字面量：键名没有双引号，字符串用的是单引号，例如：

```
[
  {
    itemType: 'Rifle Riven Mod',
    compatibility: 'AX-52',
    rerolled: false,
    avg: 65.24,
    ...
  }
]
```

所以 `JSON.parse()` / `response.json()` 一定会抛异常。页面里内置了一个小型容错解析器：
先尝试严格 JSON，失败后把这种字面量规范化成合法 JSON 再解析（支持单引号字符串、未加引号的键、
转义字符、`undefined`/`NaN`/`Infinity` 以及尾随逗号）。

## 在 GitHub Pages 上托管
1. 在 GitHub 上新建仓库（或把 `index.html` 上传到已有仓库）。
2. 打开 **Settings → Pages**。
3. 在 **Build and deployment** 下把 **Source** 设为 **Deploy from a branch**，选择分支（如 `main`）和 `/ (root)`，点击 **Save**。
4. 稍等片刻即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

> 该接口返回 `Access-Control-Allow-Origin: *`，浏览器可直接跨域读取，通常不会走代理回退。
