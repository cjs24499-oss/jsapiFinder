# jsapiFinder

前端 JS 接口面测绘器。给一个入口 URL，或者一堆已经下载到本地的 JS，产出去重后的接口路径清单。

单文件、只用标准库、不绑定任何目标。Python 3.6 以上直接跑。

> 下文的路径按“仓库根目录是 ai/”来写，也就是 `tools\api_surface.py`。
> 如果你把仓库根目录设在 tools/ 下，把所有 `tools\` 前缀去掉即可。

---

## 它解决什么问题

现代前端把接口路径全藏在打包产物里，而且分成几十个 chunk 按需加载。
手工在 Burp 里翻 JS 找接口，最大的问题不是看不出来，而是**不知道漏了多少**。

这个工具做两件事。

**一是把引用闭合。** 从入口页开始，抽出它引用的 JS，下载，再从这些 JS 里抽它们引用的 JS，反复求差集直到没有新文件。
一个 Vite 或 webpack 项目通常有 30 到 300 个 chunk，只抓入口页那一两个，接口面能差十几倍。

**二是把路径抽干净。** 覆盖四种常见写法：引号里的字面量、模板串、`request("x")` 这类封装、`url:"前缀"+变量` 的拼接。
抽出来的是相对路径，不是可直接访问的完整 URL，前缀要你自己回拦截器看 `prefix` / `baseURL`。

它不是扫描器，不发探测 payload，只做“把接口面完整列出来”这一件事。

---

## 快速开始

### 主动模式（会对目标发请求，必须有授权）

```powershell
python "tools\api_surface.py" --url http://host:port/ --out out
```

跑完看 `out\endpoints.txt`，里面就是这套前端里出现过的全部接口路径，可以直接喂给 Burp Intruder 或 ffuf 当字典。

静态资源在独立域名上时，host 会被策略挡住，需要显式放行：

```powershell
python "tools\api_surface.py" --url https://host/ --allow-host static.host cdn.host --out out
```

同主域的子域可以用开关，但**第三方系统不要用**，那是越权：

```powershell
python "tools\api_surface.py" --url https://host/ --allow-sub --out out
```

### 本地模式（零请求，只读）

从 Burp 导出的 JS、或者客户给的前端源码包，一个请求都不发：

```powershell
python "tools\api_surface.py" --dir "D:\产物" --out 产物_api
```

这种模式还能当验收用：先跑一次，`missing_refs.txt` 会告诉你目录里还缺哪些被引用的 JS。
把缺的补进来再跑，直到缺失为 0，说明手上的 JS 已经完整，接口面不会再涨。

---

## 参数

| 参数           | 默认  | 说明                                                         |
| -------------- | ----- | ------------------------------------------------------------ |
| `--url`        | 无    | 主动模式入口地址。和 `--dir` 二选一                          |
| `--dir`        | 无    | 本地模式目录。和 `--url` 二选一                              |
| `--out`        | `out` | 产出目录                                                     |
| `--max`        | 400   | 主动模式最多下载多少个资源                                   |
| `--max-wp`     | 300   | webpack hash 表还原时，每条表最多穷举多少候选。设 0 可完全不发这类请求 |
| `--timeout`    | 15    | 单请求超时秒数                                               |
| `--allow-host` | 无    | 额外放行的 host，可跟多个，支持带端口                        |
| `--allow-sub`  | 关    | 放行同主域的子域                                             |

---

## 产出文件

默认写进 `--out` 指定的目录，十份文件。

| 文件                | 内容                               | 怎么用                                                       |
| ------------------- | ---------------------------------- | ------------------------------------------------------------ |
| `endpoints.txt`     | 去重后的接口路径                   | 主产物。喂给 Intruder 或 ffuf 当路径字典                     |
| `params.txt`        | URL 里的 query 参数名              | 构造报文时对照，提示哪些接口带参                             |
| `fragments.txt`     | 纯前缀和被拼接切碎的片段           | 别当接口。但 `/delete` 这类碎片提示你能拼出真实路径          |
| `chunks.txt`        | 真正下载成功的资源清单             | 判断闭合到第几层。数量太少说明被打断过                       |
| `skipped.txt`       | 被 host 策略拦下的引用             | **重点看这个**。有内容说明你漏了静态域，补 `--allow-host` 重跑 |
| `failed.txt`        | 下载失败的原因                     | 404 是正常的噪音（hash 表穷举的落空候选）；403 才是信号，说明路径存在但无权限 |
| `sources.txt`       | sourcemap 里的原始模块路径         | 能看出项目目录结构，有时直接暴露 `api/user.js` 这种模块名    |
| `reconstructed.txt` | hash 表还原出的 chunk 名单         | 相对路径，配合 `publicPath` 拼出真实地址                     |
| `missing_refs.txt`  | 本地模式下被引用但目录里没有的文件 | 补齐清单。重跑到空，说明引用已闭合                           |
| `report.txt`        | 总览                               | 构建工具、publicPath、前缀线索、各项统计。先看这个           |

`report.txt` 里有两行最值得先看：`构建工具识别` 和 `前缀/基址线索`。
前者决定分包形态，后者决定你拼完整 URL 时该加什么。

---

## 工作原理

**引用集合反复求差集。** 入口页的引用进来，下载，抽引用，再进队列，直到队列空或撞 `--max`。
队列按优先级出队，同优先级先进先出：`chunk`、`vendor`、`runtime` 类文件先拉，`.map` 放最后，避免额度被一条链吃光。

**引用识别不只看字面量。** 允许 `app.js?v=1.2` 这种带时间戳的写法，也认 `<script type="module">` 内联块里的 `import`、`importmap` 里的 JSON 映射、`<link rel=modulepreload>`。

**主动探清单文件。** `manifest.json`、`asset-manifest.json`、`.vite/manifest.json`、`precache-manifest`、`service-worker.js` 里直接就是全量 chunk 名单，比一层层追引用高效得多。

**跟 sourcemap。** 遇到 `//# sourceMappingURL=` 就把 `.map` 拉下来。
`sourcesContent` 里是未压缩的原始源码，接口字面量又干净又全，这条往往是收益最大的一步。

**还原 webpack 的 hash 表。** `r.u=e=>"static/js/"+e+"."+{0:"a1b2c3d4"}[e]+".js"` 这种写法，源码里根本不存在完整字面量串，只能靠解析映射表穷举出候选。结果是 `reconstructed.txt`。

**过滤对象键。** `"./src/views/U.js"` 这种出现在键位置的字符串是 webpack 模块 id，不是文件，会被剔掉，不然会白跑一堆 404。

---

## 实战注意

**授权边界。** 主动模式会真的发请求。默认只跟同主机（含不同端口），跨域一律拦下并记进 `skipped.txt`，就是怕顺手打到第三方系统。放行要你显式写 `--allow-host`。

**404 噪音。** hash 表穷举天然会有一批落空，`failed.txt` 里一片 404 是正常的，不代表目标有问题。
演练时注意请求量，D 类目标或带 WAF 的系统容易被自己的请求刷进拦截名单。不想发就 `--max-wp 0`。

**拿不到登录后的分包。** 它不带 cookie、不登录。菜单点开才加载的 chunk 它看不到。
正确做法是在 Burp 里正常操作一遍系统，把流量全部导出，再用 `--dir` 模式补一遍。

**抽到的是相对路径。** `report.txt` 里的前缀线索只是提示，真实 URL 必须回 `axios.create` 或拦截器看 `baseURL`，工具拼不出来，也不该瞎拼。

**别把它当扫描器。** 它不判断接口是否未授权、不测参数、不发 payload。发现接口之后要做什么，是下一步的事。

---

## 已知盲区

纯变量拼接的 `import("./views/" + name + ".js")` 抓不到，运行时才知道名字。只能靠 sourcemap 或清单文件兜。

403 和 404 一样只记进 `failed.txt`，不参与闭合判断。不过 403 是有效情报：路径确实存在，只是当前身份没权限。

请求头里声明了 `Accept-Encoding: identity`，如果服务器仍强制返回压缩流，内容会解析不出来，只能先手工解压再走本地模式。

