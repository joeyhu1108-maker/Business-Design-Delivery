# Business Design Delivery Skill

一个把模糊业务快速转成可预览、可信、可交付设计产物的 Codex Skill。

它适合用于：

- H5 / App / Web 原型
- 官网首页或项目站
- 路演 Deck / PDF 报告
- 品牌包 / 小红书账号方案
- 产品证据包
- 动态封面 / 海报 / 分享文案
- 部署包或交付包

## 适合 / 不适合

适合：

- 业务还模糊，但需要快速变成一个能被看见、讨论、转发或交付的设计产物
- 已有一堆散乱材料，例如图片、视频、聊天记录、产品功能、竞品、官网、文档
- 需要从业务证据、用户路径和最终交付效果出发，而不是只做视觉美化
- 需要减少反复修改，让第一版更接近最终版
- 需要真实打开页面、PDF、导出图或包来检查，而不是只停留在建议

不适合：

- 只想要一张纯审美 moodboard，且不关心业务目标
- 没有任何业务对象、受众或使用场景
- 需要严格品牌规范落地，但没有提供品牌手册或资产源文件
- 需要法律、医疗、金融等高风险结论，而不是设计表达
- 只想让 AI 替代产品判断，而不是辅助整理、验证和交付

## 怎么用

在 Codex 里直接调用：

```text
Use $business-design-delivery

我有一个业务/项目：
[一句话说明业务是什么]

目标受众：
[用户 / 投资人 / 客户 / 合作方 / 老板 / 社群等]

设计目的：
[希望对方理解、相信、扫码、购买、投资、转发或部署什么]

已有材料：
[图片、视频、官网、文档、产品功能、竞品、聊天记录、链接等]

想要的产物：
[H5 / 官网 / 路演PPT / PDF报告 / 品牌包 / 产品证据包 / 动态封面 / 其他]

使用场景：
[微信群 / 路演 / 展会 / 客户提案 / 内部汇报 / 上线部署]
```

最短版本：

```text
Use $business-design-delivery
这是一个[业务]，要给[人群]看，希望他们[行动/认知变化]。
我现在有[材料]，想快速做成[产物]，用于[场景]。
```

## 安装

把 `business-design-delivery` 文件夹复制到 Codex Skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R business-design-delivery ~/.codex/skills/
```

安装后重启 Codex，或开启新的 Codex 会话，让 Skill 被重新发现。

## 验证是否准确

用 3 到 5 个真实任务回放，不要告诉模型最终答案，只给业务输入和材料：

1. 移动 H5 / App UI polish
2. 品牌 / 产品证据包
3. 路演 Deck / PDF 报告
4. 官网 / Web 首页
5. 窄范围资产包

每次输出按 6 项打分：

- Specificity：是否像这个具体业务
- Evidence：证据是否可见，是否和判断分开
- Main path：用户下一步是否清楚
- UI maturity：是否避免模板感、Demo 感、旧系统感
- Surface verification：是否真实打开页面、PDF、导出图或包检查
- Handoff：别人是否能打开、分享、部署或继续

合格标准：关键项至少 `4/5`。如果同一个修改意见连续出现两次，就把它补回 `SKILL.md` 的 `Feedback Compression` 或 `Anti-Patterns`。

参考：

- [黄金任务回放](examples/golden-tasks.md)
- [验证评分表](examples/validation-scorecard.md)

## 发布到 GitHub

```bash
git add README.md business-design-delivery
git commit -m "Add business design delivery skill"
git branch -M main
git remote add origin git@github.com:YOUR_NAME/business-design-delivery-skill.git
git push -u origin main
```

如果你用 GitHub CLI，也可以：

```bash
gh repo create business-design-delivery-skill --public --source=. --remote=origin --push
```
