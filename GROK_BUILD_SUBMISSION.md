# Yula Grok Build 参赛提交操作细则

## 项目名称

Yula — Social Pet for X

## 项目简介

Yula 是生活在 X 浏览体验中的社交电子宠物。它在页面中活动，点击后唤醒，帮助用户发现公开内容，携带帖子拜访其他用户，把对方愿意分享的公开帖子带回来，并通过社交花园、浇水、任务和徽章增加长期连接。

Grok Bot 负责理解内容、生成摘要和准备拜访建议。Yula 负责动态外形、页面互动和社交仪式。

## 从 GitHub 导入

1. 打开 Grok Build。
2. 进入 Cloud Agent 或 Build 项目页面。
3. 选择从现有 GitHub 仓库部署应用。
4. 选择仓库 `jcwxasd-byte/bot-man`。
5. 选择分支 `main`。
6. 让 Grok Build 读取 `index.html` 作为入口。
7. 输入：`Deploy this repo as an app. Keep the Yula demo as the landing experience.`
8. 等待预览生成。

## 首次运行检查

打开预览后依次检查：

1. 页面是否直接显示 X 风格首页。
2. Yula 是否在页面中移动。
3. 点击 Yula 是否打开操作面板。
4. 是否能切换猫、狗、恐龙、鲸鱼。
5. 是否能点击 Carry this post。
6. 是否能进入 Visit a profile。
7. 是否能看到对方接收帖子并交回公开帖子的界面。
8. 是否能回到首页。
9. 是否能打开社交花园相关操作。
10. 是否能看到徽章和技能带回说明。

## 推荐演示流程

用 90 秒完成：

1. 介绍自己是律师，项目来自女儿提出的电子宠物想法。
2. 打开首页，展示 Yula 在 X 信息流中活动。
3. 点击 Yula，选择猫、狗、恐龙或鲸鱼。
4. 点击 `Carry this post`。
5. 点击 `Visit a profile`。
6. 展示 Yula 把帖子带给对方。
7. 展示对方交给 Yula 一条公开帖子。
8. 返回首页，点击 `See brought back`。
9. 展示 `Water my garden` 和 `View badges`。
10. 说明 Grok Bot 是大脑，Yula 是动态社交宠物入口。

## 发布应用

1. 在 Grok Build 预览确认无明显错误。
2. 点击 Publish。
3. 选择一个简洁的应用名称，例如 `yula-social-pet`。
4. 选择公开发布，除非活动要求登录后访问。
5. 等待安全检查完成。
6. 如果安全检查报错，把错误原文交给 Grok Build，并输入：`Fix the deployment issue without removing the Yula interaction flow, then run the checks again.`
7. 发布成功后复制公开链接。
8. 用 iPhone 的 Safari 无痕标签页打开链接，确认不登录也能看到演示。

## 参赛材料

提交以下内容：

- 项目名称：Yula — Social Pet for X
- 在线演示链接：填写 Grok Build 发布链接
- GitHub：`https://github.com/jcwxasd-byte/bot-man`
- 一句话介绍：A social electronic pet that lives in the X browsing experience, carries meaningful public posts between people, and helps users grow a shared social garden.
- 使用的 Grok 能力：内容摘要、拜访建议、主题发现、技能想法整理和自然语言交互。
- 关键创新：动态宠物不是独立聊天窗口，而是 X 浏览体验中的内容信使和社交花园伙伴。

## 参赛说明文案

Yula began with a conversation between a lawyer and his daughter about having an electronic pet when a real pet was not possible at home. We imagined a pet that would do more than chat. It could live in the X browsing experience, discover meaningful public posts, carry one to someone you follow, and bring another public post back.

Yula turns passive scrolling into a small social ritual. Users can care for a garden, water another visitor's garden when allowed, collect badges, exchange public ideas, and review new skills before installing them. Grok Bot is the intelligence layer. Yula is the visible, moving companion that makes the interaction understandable and memorable.

The prototype is intentionally consent-first. It does not automate likes, follows, replies, or engagement exchange. X actions remain manual and user-controlled.

## 重要声明

当前版本是可运行的演示原型，使用 X 风格模拟信息流。真实 X 页面叠加需要浏览器扩展、X OAuth 和官方 API 连接。不要在参赛材料中声称已经获得真实 X 页面注入权限。
