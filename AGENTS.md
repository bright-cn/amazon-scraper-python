# 供在此仓库中工作的编码智能体阅读

更改任何内容前，请先阅读本文。以下每一行均已于 2026-09-21 使用实时 API 或已安装的 SDK `brightdata-sdk` 2.5.2 验证。

## 会产生费用的调用

评论按每条评论一个积分计费，而且**此 SDK 的上限设置完全不起作用**。

`reviews(url, pastDays=None, keyWord=None, numOfReviews=None, timeout=240)` 接受全部三个参数，但不会发送其中任何一个。请求仅根据 URL 构建：

    # Note: pastDays, keyWord, numOfReviews are not supported by the API
    payload = [{"url": u} for u in url_list]

该注释有误。`GET /datasets/v3/scrapers?domain=amazon.com` 将 `max_reviews` 列为评论爬虫工具的输入，Bright Data 自己的示例输入也将其设为 20。SDK 不会将 `numOfReviews` 映射到该参数。

因此，`reviews(url, numOfReviews=20)` 会请求全部评论，并且不会发出警告。`B0CRMZHDG8` 显示有 205,036 条评论。这只需一次调用。

问题记录在 [sdk-python#62](https://github.com/brightdata/sdk-python/issues/62)。当 SDK 开始发送该参数时，有一项测试会失败。在此之前，README 中的任何代码块都不得调用 `reviews`，另有一项测试会强制执行此规则。

JavaScript SDK 也存在同样的缺口，但会明确失败，以“Unrecognized key”为由拒绝 `max_reviews`（sdk-js#37）。而这里会接受上限参数，但将其丢弃。

## 身份验证

- SDK 会从环境变量、从其安装目录开始向上搜索找到的 `.env` 文件（因此，当 virtualenv 位于项目内时，就是项目根目录），或从 Bright Data CLI 登录信息中读取 `BRIGHTDATA_API_TOKEN`。对应的 JavaScript 版本不会读取 `.env`；不要把它的说明复制到这里。
- 始终使用 `SyncBrightDataClient(auto_create_zones=False)`。创建区域需要付款方式，而此仓库从不使用区域。

## API 的行为方式

- `timeout` 的单位是秒，Amazon 默认值为 240。对应 Node 版本中的 `pollTimeout` 单位是毫秒。
- 还有第二个超时设置：`SyncBrightDataClient(timeout=30)` 限制每个 HTTP 请求，包括下载已完成的快照。“Failed to fetch results: Request timeout after 30 seconds”指的就是这个超时，提高调用的 `timeout` 无济于事。
- `products` 接受 URL，而非 ASIN。`product_url()` 会写入一个 `/dp/` URL。
- 产品数据集是 `gd_l7q7dkf244hwjntr0`，即控制面板中显示的 ID。它有 119 个字段；一条产品记录会包含其中 99 或 100 个字段。
- 失效的 ASIN 会返回一行数据，其错误内容为“The navigation resulted in a dead page (404 status code)”。请匹配消息文本，而不是错误代码。
- URL 列表会作为一个任务处理。API 按记录计费，而不是按任务计费。

### SDK 错误标记列表结果

对于 URL 列表，`_scrape_urls` 会按位置将数据行与输入配对：

    for url_item, data_item in zip(url_list, result.data):
        ScrapeResult(success=True, data=data_item, url=url_item, ...)

API 每次运行返回的数据行顺序都不同。

- 列表输入时绝不要读取 `ScrapeResult.url`。`attribute()` 会根据每行自身的 `asin` 将其与 ASIN 匹配，并在必要时回退到 `input_url`、`input["url"]` 或 `url` 中的 ASIN。
- 在列表结果中，`success` 始终为 `True`，包括错误行。请读取数据行本身。
- 失败或超时时，该方法返回一个 `ScrapeResult`，而不是列表。
- 问题记录在 [sdk-python#60](https://github.com/brightdata/sdk-python/issues/60)。

## 此 SDK 不具备的功能

- 无法通过关键词、分类 URL、畅销商品 URL 或 UPC 发现完整产品记录。API 支持这四种方式，JavaScript SDK 也已提供。
- `client.search.amazon.products(keyword=...)` 确实存在，但它读取的是产品搜索数据集 `gd_lwdb4vjm1ehb499uxs`：约含 30 个字段的搜索结果行，而非产品记录。它没有用于限制返回行数的参数，也不会发送 `pages_to_search`，因此 README 只介绍它，不会实际运行。
- 没有任何功能会访问产品全局数据集 `gd_lwhideng15g8jg63s7`，而按卖家、按品牌以及按其他 Amazon 域名发现产品的功能都位于该数据集中。

## 架构

- 绝不要硬编码字段列表。
- API 将 `seller_name`、`zipcode` 和 `coupon` 标记为 `pii: true`。卖家数据集还会标记 `email` 和 `seller_phone_number`。
- `get_metadata()` 会丢弃该标记：每个 `DatasetField` 仅保留 `type`、`active`、`required` 和 `description`。请读取原始端点 `https://api.brightdata.com/datasets/gd_l7q7dkf244hwjntr0/metadata`，就像 `live.yml` 中生成字段表的步骤一样。问题记录在 [sdk-python#61](https://github.com/brightdata/sdk-python/issues/61)。
- 完整文档索引：https://docs.brightdata.com/llms.txt

## API 会间歇性停滞，并限制突发请求

- 有些时段，大多数任务会一直停滞到轮询截止时间，然后返回 `timeout`。如果实时检查显示红色，而唯一症状是超时，很可能就是这种情况：重新运行即可。
- 同一账户同时发出大量请求时，会返回“Your system is sending too many of this type of request”。有效输入也会因此失败。等待一段时间后会恢复。
- 因此，各个爬虫仓库的定时运行时间会错开，分布在 UTC 06:00 至 07:20，README 矩阵也每次只运行三个任务。

## 在此仓库中工作

- `pytest` 可离线运行且不需要令牌。`ruff check .` 必须通过。
- CI 会在一台空白机器上使用 README 自身的命令进行安装。每周工作流会针对真实 API 执行 README 中的每个围栏代码块。
- 字段表和“last verified”徽章由每日运行自动重写。不要手动编辑它们。
- 保持精简：15 个文件，约 300 行 Python。不要添加重试、去重、调度、数据库、异步示例或并发功能。
