# 字段

以设置项的 `id` 为准。界面文案来自语言包。下面这些字段都可写。这个模板没有微信字段。

## 全站

| id | 类型 | 作用 |
| --- | --- | --- |
| `logo_url` | 图片 | 站点 Logo |
| `avatar_url` | 图片 | 默认头像 |
| `request_form_url` | 文本 | 请求表单链接 |
| `robot_name` | 文本 | AI 助手名称 |
| `ai_search_completed_text` | 文本 | AI 完成提示文案 |
| `section_faqs_on` | 开关 | 显示 FAQs 版块 |
| `section_faqs_title` | 文本 | FAQs 版块标题 |
| `section_faqs_description` | 文本 | FAQs 版块描述 |
| `section_faqs_menu` | 多行文本 | FAQs 导航配置 |
| `section_products_on` | 开关 | 显示产品版块 |
| `section_product_type` | 开关 | 产品列表按分类显示 |
| `section_product_title` | 文本 | 产品版块标题 |
| `section_products_description` | 文本 | 产品版块描述 |
| `product_categories` | 文本 | 产品大类设置 |
| `section_topics_on` | 开关 | 显示话题版块 |
| `section_topic_title` | 文本 | 话题版块标题 |
| `section_topics_description` | 文本 | 话题版块描述 |
| `topics_menu` | 多行文本 | 首页话题导航配置 |
| `section_downloads_on` | 开关 | 显示下载版块 |
| `section_downloads_title` | 文本 | 下载版块标题 |
| `section_downloads_description` | 文本 | 下载版块描述 |
| `section_downloads_slug` | 文本 | 下载栏目路径 |
| `section_contact_on` | 开关 | 显示联系版块 |
| `section_contact_title` | 文本 | 联系版块标题 |
| `email` | 文本 | 邮箱 |
| `phone` | 文本 | 电话 |
| `phone_name` | 文本 | 电话说明 |
| `chat_url` | 文本 | 在线聊天链接 |
| `chat_name` | 文本 | 聊天显示名称 |
| `contact_url` | 文本 | 联系表单链接 |
| `contact_name` | 文本 | 联系表单显示名称 |
| `header_menu` | 多行文本 | 页头导航菜单 |
| `footer_menu` | 多行文本 | 页脚菜单 |
| `company_info` | 文本 | 页脚版权信息 |
| `friend_links` | HTML | 页脚社交媒体 |
| `font_html` | HTML | 自定义字体 |
| `head_html` | HTML | head 内 HTML |

## 首页

| id | 类型 | 作用 |
| --- | --- | --- |
| `tags` | 标签 | 标签 |
| `description` | 文本 | 一句话描述 |
| `hero_image_url` | 图片 | Hero 图片 |
| `text_color` | 颜色 | Hero 字体颜色 |

## 栏目壳

这些是列表壳，不是导入正文。`products`、`downloads`、`faqs` 只有标题和摘要。`videos` 多一个视频格式。

| id | 类型 | 用在 | 作用 |
| --- | --- | --- | --- |
| `title` | 文本 | `products`、`downloads`、`faqs`、`videos` | 标题 |
| `description` | 多行文本 | `products`、`downloads`、`faqs`、`videos` | 摘要 |
| `video_type` | 单选 | 仅 `videos` | 视频格式 |

## 产品详情

`product` 可以再挂 `faqs`、`videos`、`downloads`。它不是导入正文。

| id | 类型 | 作用 |
| --- | --- | --- |
| `title` | 文本 | 标题 |
| `description` | 多行文本 | 摘要 |
| `content` | 富文本 | 内容 |
| `thumb_image_url` | 图片 | 封面图 |
| `hero_image_url` | 图片 | 详情页封面图 |
| `tags` | 标签 | 标签 |
| `external_title` | 文本 | 外部链接标题 |
| `external_url` | 文本 | 外部链接（了解更多） |

## 文章与视频

导入正文用 `page`（带封面）。`post` 是无封面文章。`video` 是视频详情。

| id | 类型 | 用在 | 作用 |
| --- | --- | --- | --- |
| `title` | 文本 | `page`、`post`、`video` | 标题 |
| `description` | 多行文本 | `page`、`post`、`video` | 摘要 |
| `content` | 富文本 | `page`、`post`、`video` | 内容 |
| `thumb_image_url` | 图片 | 仅 `page` | 封面图 |
| `tags` | 标签 | `page`、`post`、`video` | 标签 |
| `youtube_id` | 文本 | 仅 `video` | YouTube 视频 ID |
| `video_url` | 视频 | 仅 `video` | 视频 |
