# 项目交接：抖音「你的第一个AI产品」挑战赛 · 4 张兴趣卡

> 写给下一个接手的人 / 新会话：按本文档即可继续，不需要重新探索。

## 一、基本信息

- **比赛**：抖音 AI 创变者计划「你的第一个AI产品」上线挑战赛，已报名
- **作品提交截止**：2026-12-10 23:59
- **官方指南**：https://v2ig.cn/bjb1hQHtFrg （飞书，需登录）
- **作品提交问卷**：https://v2mg.cn/UKg9h-SJu2E/
- **传播奖问卷（可选）**：https://v2mg.cn/CW7hy0dNfFo/
- **答疑群**：https://v2mg.cn/O3CZ-slN1xU/
- **流程要求**：作品必须先在「抖音创作者中心 → AI 工坊」完成创作/发布并通过平台审核，再填问卷参赛。报名后人工开白名单约 24 小时，开白后不再需要邀请码。

## 二、项目位置与线上地址

- **本地目录**：`C:\Users\lenovo\Desktop\interest-cards`（已是 git 仓库，有 .gitignore）
- **GitHub**：https://github.com/hhchhc1/interest-cards （账号 hhchhc1，公开）
- **线上预览（GitHub Pages，已全部部署）**：

| 卡片 | 地址 |
|---|---|
| 默契大挑战 | https://hhchhc1.github.io/interest-cards/01-moqi/ |
| 一分钟人格测试 | https://hhchhc1.github.io/interest-cards/02-personality/ |
| AI 梦境画廊 | https://hhchhc1.github.io/interest-cards/03-dream/ |
| 冷知识探索器 | https://hhchhc1.github.io/interest-cards/04-facts/ |
| 合集主页 | https://hhchhc1.github.io/interest-cards/ |

四个都是**单文件 H5**（各自 `index.html`，内嵌 CSS/JS，无构建步骤），外加 `img/mascot.png`（去白底的黄色抱心小人图标，四份相同）。

## 三、各作品现状

1. **默契大挑战**：出题 5 题 → 生成含答案的 base64url 分享链接 → 朋友打开直接答题 → 出默契分。**跨设备必须走链接**（6 位暗号仅同浏览器有效，localStorage 存本地）。
2. **人格测试**：5 题 → 6 种人格结果卡 → 可导出 PNG。
3. **AI 梦境画廊**：输入梦境 → 智谱 CogView-3-Flash 真生图 → 画作 + 主题标题 + 「梦境解码」（意象/情绪/提示/传统说法）。要点：
   - 提示词已改为**写实日常**（不要写"超现实"，会把日常场景画歪）
   - 敏感词只做温和改写、保留主体，详见文件内 `DREAM_VISUAL_MAP`
   - 失败自动用主题氛围重试一次，再失败回退本地 Canvas 手绘（不会白屏）
   - 免费模型有并发限制，图右下"AI生成"水印是官方强制、无法关闭
4. **冷知识探索器**：20 条冷知识 3D 翻牌 + 投票 + 三级成就。

## 四、API Key（重要）

- **智谱 BigModel**（bigmodel.cn）已注册并实名，已建「标准 API key」。
- Key 目前**直接写在 `03-dream/index.html` 的 `ZHIPU_KEY` 常量里**（公开可见，权宜之计），本地 `interest-cards\.env` 也存了一份（已 gitignore）。
- 免费模型 CogView-3-Flash：0 元、不限次数（受并发限制），已验证账单无扣费。
- **Vercel 登录被风控**（"account requires further verification"），代理方案没落地。后续若能登上 Vercel，把仓库 Import + 设环境变量 `ZHIPU_API_KEY`，再把 `03-dream/index.html` 顶部 `DREAM_API` 填成 `https://xxx.vercel.app/api/dream` 并清空 `ZHIPU_KEY`，然后作废旧 Key。后端函数已写好在 `api/dream.js`（默认智谱，可切豆包）。

## 五、环境与操作注意

- **推送 GitHub 需要代理**（本机 127.0.0.1:7897），命令形如：
  `git -c credential.helper= -c credential.helper=store -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin main`
  提交用 `-c user.name="Han Haocheng" -c user.email="3389241168@qq.com"`
- **浏览器自动化验证后必须清理**：会留下大量 `--headless=new` 的 Edge 进程，只杀带 `--headless` 或 Temp 用户目录的，别动用户正常浏览器。
- 手机访问 github.io 若打不开，需要开代理。

## 六、还没做的事（按优先级）

1. **等/确认 AI 工坊白名单已开通** → 用报名时的抖音账号进「抖音创作者中心 → AI 工坊」。
2. **兴趣卡 CLI 已装好**（interest-card-cli 0.4.4 + skill），但**还没登录成功**（当时卡在加白）。加白后：CLI 登录 → `create --blank` → `pull` → 把这 4 个 H5 按兴趣卡工程结构（卡面 `opencard/src/`、落地页 `src/`）改造上传 → 预览/发布 → 平台审核。
3. **初始只能建 2 张卡**：先上「默契大挑战」和「人格测试」，过审提额后再上「梦境画廊」「冷知识探索器」。
4. 审核通过后填作品提交问卷；可选填传播奖问卷。
5. 注意官方禁区：不做文档/文件操作类兴趣卡；不做陌生人社交匹配；玄学类仅允许科普，我的作品均不涉及。

## 七、如需继续打磨

直接在 `C:\Users\lenovo\Desktop\interest-cards` 改对应 `index.html`，改完 push 即自动更新 GitHub Pages（约 1 分钟）。

**用户要求：每次改完附上 4 张卡的网址。**
