# 结构

范围是 cms。快速开始放入网址或文件时，只建这个模板的站点，确认栏目后再写成站点页面，不建知识库。

`seeds/` 里有一套示例站。选「先用示例体验」时用这套种子，种子自己已有栏目，会跳过编排。

## 三层

1. 首页 `templates/index.liquid`。子页面是四类栏目壳：`products`、`downloads`、`faqs`、`videos`。
2. 栏目壳只负责列表和标题，不是导入正文。
3. 手册正文是 `templates/page.liquid`，有可写的 `title` 和 `content`。另有无封面文章 `post`、视频 `video`。产品详情 `product` 下面还可以挂 `faqs`、`videos`、`downloads`。

| 模板 | 角色 | 子页面 |
| --- | --- | --- |
| `products` | 产品分类壳 | `product` |
| `product` | 产品详情 | `faqs`、`videos`、`downloads` |
| `downloads` | 下载列表壳 | `post`、`downloads` |
| `faqs` | FAQ 列表壳 | `post`、`faqs` |
| `videos` | 视频列表壳 | `video`、`videos` |
| `page` | 带封面的文章，导入正文 | 无 |
| `post` | 无封面文章 | 无 |
| `video` | 视频详情 | 无 |

导入正文用 `page`。不要把 `products`、`faqs`、`videos`、`downloads` 或 `product` 写成 `page_template`。

## 提问

搜索页是 `templates/search.liquid`，页内有 AI 输入，搜索页自己作答。`tag` 没有字段 schema，不是内容模板。提问入口是 `-/search`，不要写成 `/`。
