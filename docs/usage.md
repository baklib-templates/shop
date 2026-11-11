# 怎么用

1. 用这个模板建 cms 站点。手册写在站点页面上，不要再建知识库。
2. 还没有自己的内容时，可以用 `seeds/` 里的示例站看结构。示例会跳过编排。
3. 自己搭栏目时：首页用 `index`，下面建栏目壳 `products`、`downloads`、`faqs`、`videos`。产品详情用 `product`，产品下还可以挂 `faqs`、`videos`、`downloads`。带封面的手册用 `page`，无封面文章用 `post`，视频用 `video`。
4. 从网址或文件导入时，正文写成 `page`，挂到确认后的栏目下。不要把 `products`、`faqs`、`videos`、`downloads` 写成导入正文。
5. 首页版块用全站开关控制：FAQ、产品、话题、下载、联系。AI 助手名称是 `robot_name`。
6. 搜索页 `templates/search.liquid` 自己有 AI 输入框，搜索页作答。提问入口是 `-/search`。

编排方案见 [activation.yml](activation.yml)：手册沿用来源目录、每个顶层目录收成手册栏目，或手册正文集中到首页。
