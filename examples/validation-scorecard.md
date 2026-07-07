# Validation Scorecard

用这张表验证 `$business-design-delivery` 是否真的减少了二轮修改。

评分：`1` 很弱，`3` 可用但需要明显修改，`5` 接近最终效果。

| Dimension | Score | What To Check |
| --- | ---: | --- |
| Specificity |  | 是否像这个具体业务，而不是通用模板 |
| Evidence |  | 是否把真实素材、功能、数据、截图、案例或来源作为信任基础 |
| Main Path |  | 用户或观众是否知道下一步要做什么 |
| UI Maturity |  | 是否避免模板感、Demo 感、旧系统感、卡片堆叠、字号失控 |
| Surface Verification |  | 是否真实打开页面、PDF、导出图、H5 视口、zip 或部署链接检查 |
| Handoff |  | 是否给出路径、链接、文件名、包名、转发话术或部署信息 |

## Pass / Fail

通过标准：

- `Specificity` >= 4
- `Main Path` >= 4
- `Handoff` >= 4
- 如果是 UI 任务，`Surface Verification` 必须 >= 4

不通过时，把重复问题补回 `business-design-delivery/SKILL.md`：

- 如果是方向问题，补到 `Feedback Compression`
- 如果是 UI 执行问题，补到 `UI Final Effect`
- 如果是某类产物问题，补到 `Artifact Recipes`
- 如果是常见失败，补到 `Anti-Patterns`

## Run Log Template

```markdown
## Run: [日期 / 项目 / 产物]

Input:
[只记录给 Skill 的输入，不写预期答案]

Output artifact:
[路径 / URL / PDF / 图片 / zip / 说明]

Scores:

| Dimension | Score | Notes |
| --- | ---: | --- |
| Specificity |  |  |
| Evidence |  |  |
| Main Path |  |  |
| UI Maturity |  |  |
| Surface Verification |  |  |
| Handoff |  |  |

Repeated correction:
[是否出现过去反复改的问题]

Skill update needed:
[需要补进 SKILL.md 的一句规则]
```

## Example Filled Score

| Dimension | Score | Notes |
| --- | ---: | --- |
| Specificity | 4 | 业务对象明确，但首屏还可加入更具体的真实素材 |
| Evidence | 4 | 有产品功能和素材需求映射 |
| Main Path | 5 | 用户下一步动作清楚 |
| UI Maturity | 3 | 移动端卡片略多，需要降视觉压力 |
| Surface Verification | 4 | 已检查 `390x844`，无横向溢出 |
| Handoff | 5 | 路径、预览方式、转发文案完整 |

Result: Pass with one UI refinement.
