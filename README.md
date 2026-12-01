# recipe-flow · 万物转配方

一个 Hana 技能包：把任意素材提炼成可复用的 Hana 配方，并在配方库里完成选配、建包、验证和登记。

与 [配方工坊](https://github.com/hayou2002/hana-recipe-studio) 配套，但**不依赖它**：没有 App 时也能直接读写 `~/.hanako/recipes`。

## 能做什么

- **选配**：先按用途、关键词、分类、类型和收藏挑选现有配方，避免建出近义包。
- **提炼**：从图片、截图、网页、文章、品牌、动画或系统结构里提取规则，而不是照抄一次成品。
- **建包**：按 Hana 配方契约生成 `~/.hanako/recipes/<recipe-id>/`，包含 `SKILL.md`、`assets/*.card.html` 与状态骨架。
- **结构型配方**：`recipe-type: structure` 覆盖模块图、依赖图、数据流、调用链、时序图、ER 图、部署拓扑、状态机。
- **登记**：打开配方工坊刷新，检查预览问题、分类与收藏。

## 安装

1. 在 Releases 下载 `recipe-flow-X.Y.Z.skill`。
2. 在 Hana 的技能安装入口导入，并启用给需要的 Agent。
3. 新建会话后使用「万物转配方」或直接描述任务。

Hana 的技能按 Agent 启用；安装成功不等于已启用。不要直接改写受管的技能目录。

## 与配方工坊的关系

配方工坊在运行时提供三个只读工具，能用就优先用：

- `recommend_recipes({ intent, limit, type, category })`
- `list_recipe_cards({ query, category, type, favoritesOnly })`
- `get_recipe_card({ id })`

工具不可用时，直接读 `~/.hanako/recipes/*/SKILL.md` 的 `name`、`description`、`recipe-type`、`keywords` 和模板清单。

## 为什么单独成包

Hana 允许 v2 App 自带 `skills/`，但宿主会为该目录挂文件监听。Windows 下这个句柄会阻止 App 目录被重命名，导致 App 更新报 `EPERM`。技能独立分发后，App 可以正常覆盖安装，技能也能单独迭代。

## 目录

```text
SKILL.md
references/package-contract.md
```

## 许可

[MIT](./LICENSE)
