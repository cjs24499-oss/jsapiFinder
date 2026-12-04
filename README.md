# jsapiFinder

从 Web 前端产物中提取 API 路径的工具。输入一个站点入口地址，或一份本地 JS 目录，输出去重后的接口路径清单。

单文件脚本，仅使用 Python 标准库。

## 环境

Python 3.6 及以上。无需安装依赖，直接运行。

## 用法

### 主动模式

对目标发起 HTTP 请求，从入口页面开始递归下载被引用的 JS。使用前需确认目标在授权范围内。

```powershell
python "tools\jsapiFinder.py" --url http://host:port/ --out out
```

静态资源位于其他域名时，默认会被 host 策略拦截并记录到 `skipped.txt`。确认为目标的静态域后可显式放行：

```powershell
python "tools\jsapiFinder.py" --url https://host/ --allow-host static.example.com --out out
```

放行同主域的子域：

```powershell
python "tools\jsapiFinder.py" --url https://host/ --allow-sub --out out
```

`--allow-sub` 会跟随 `*.host` 下的全部资源。范围外的第三方域名不应放行，需要时用 `--allow-host` 逐个指定。

### 本地模式

分析已下载的 JS、HTML、JSON、map 文件，不发起任何请求。

```powershell
python "tools\jsapiFinder.py" --dir "D:\raw" --out out
```

该模式会输出 `missing_refs.txt`，列出被引用但目录中不存在的文件。补齐后重跑，直至该文件为空，说明引用关系已闭合。

## 参数

| 参数           | 默认值 | 说明                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| `--url`        | 无     | 主动模式入口地址，与 `--dir` 二选一                          |
| `--dir`        | 无     | 本地模式目录，与 `--url` 二选一                              |
| `--out`        | `out`  | 输出目录                                                     |
| `--max`        | 400    | 主动模式下载的资源数量上限                                   |
| `--max-wp`     | 300    | webpack hash 表还原时每条表的最大候选数。设为 0 不发起这类请求，候选仍写入 `reconstructed.txt` |
| `--timeout`    | 15     | 单个请求的超时秒数                                           |
| `--allow-host` | 无     | 额外放行的 host，可指定多个，支持带端口                      |
| `--allow-sub`  | 关闭   | 放行同主域的子域                                             |

## 输出文件

全部写入 `--out` 指定目录。

| 文件                | 内容                                       |
| ------------------- | ------------------------------------------ |
| `endpoints.txt`     | 去重后的接口路径，可直接作为目录扫描的字典 |
| `params.txt`        | 路径中出现的 query 参数名                  |
| `fragments.txt`     | 无法构成完整路径的片段与纯前缀             |
| `chunks.txt`        | 下载成功的资源清单，用于判断闭合层数       |
| `skipped.txt`       | 被 host 策略拦截的引用                     |
| `failed.txt`        | 下载失败的原因，格式为 URL 加制表符加原因  |
| `sources.txt`       | sourcemap 中记录的原始模块路径             |
| `reconstructed.txt` | 由 hash 表还原的 chunk 相对路径            |
| `missing_refs.txt`  | 本地模式下被引用但缺失的文件               |
| `report.txt`        | 构建工具识别结果、公开路径、前缀线索与统计 |

`report.txt` 中的构建工具识别与前缀线索决定后续如何补全完整 URL。

## 处理规则

脚本按以下顺序工作。

1. 请求入口地址，提取 HTML 中的脚本引用、内联 module script、importmap、modulepreload 链接。
2. 探测常见构建产物清单：`manifest.json`、`asset-manifest.json`、`.vite/manifest.json`、`precache-manifest.js`、`service-worker.js`。
3. 下载队列按文件名排序，含 chunk、vendor、runtime 的资源优先，sourcemap 最后。
4. 每下载一个 JS 文件，提取其中出现的新引用并入队，直到队列为空或达到 `--max`。
5. 遇到 `sourceMappingURL` 时下载对应 `.map` 文件，解析 `sources` 与 `sourcesContent`。

可识别的 JS 引用形态：

- 带引号的路径，允许 `?query` 与 `#hash` 后缀，例如 `app.js?v=1.2`
- HTML 中的 `script src`、`link href`，包含不带引号的写法
- 内联 script 中的 `import` 语句与 importmap 映射
- 非对象键位置的 `.js` 字符串。对象键位置的字符串是 webpack 模块标识，会被排除
- webpack 运行时中的 hash 映射表，按表还原 chunk 候选路径

可识别的接口形态：

- 引号内以 `/` 开头的路径，包含模板字符串中的 `${}`
- `request("x")`、`axios.post("x")`、`$.get("x")` 一类的封装调用
- `url: "前缀" + 变量` 形式的拼接
- sourcemap `sourcesContent` 中的原始源码

## 限制

- 纯变量拼接的 `import("./views/" + name + ".js")` 无法解析。
- 脚本不携带 Cookie，登录后才会加载的 chunk 无法获取。此类内容需先在浏览器中操作完整流程，导出流量后用本地模式分析。
- 输出为相对路径，不含接口前缀。前缀需从 axios 配置或拦截器中的 `baseURL`、`prefix` 读取后自行拼接。
- 请求头声明 `Accept-Encoding: identity`，服务端强制返回压缩内容时无法解析。
- 不判断接口是否存在未授权访问，不发送测试参数，不构造 payload。

## 请求量

主动模式的请求数约为 `--max` 加上 hash 表还原的候选数。

hash 表还原会产生一定数量的 404，属预期结果，记录在 `failed.txt` 中，不影响其它输出。不需要该功能时用 `--max-wp 0` 关闭。

对带有 WAF 或流量审计的系统，建议先用较小的 `--max` 试跑一次，观察日志后再放开。

## 版本变更

v2 相对 v1：

- 引用匹配支持 query 与 fragment 后缀
- 同主机不同端口放行，跨域引用记录到 `skipped.txt` 而非静默丢弃
- 增加构建产物清单探测
- 增加 sourcemap 解析
- 增加 webpack hash 表还原
- 增加本地模式的缺失文件清单
- 下载队列由后进先出改为按优先级排序

## 验证方式

在本地构造的模拟 webpack 站点上做过对照测试。入口引用写作 `runtime.abc123.js?v=3`，chunk 中的接口仅存在于 sourcemap 的 `sourcesContent` 中。

| 项目               | v1   | v2   |
| ------------------ | ---- | ---- |
| 下载并解析的文件数 | 3    | 9    |
| 提取端点数量       | 2    | 8    |

v2 的 9 个文件中包含 1 个 sourcemap 与 1 个构建产物清单。v1 在入口层即中断，原因是 `?v=3` 未被匹配。

本地模式闭合测试：目录中仅有入口页与一个 runtime 文件时输出 4 条缺失（包含 `.map`），补齐后重跑结果为 0 条。

测试全过程仅访问 `127.0.0.1` 上的临时服务。
