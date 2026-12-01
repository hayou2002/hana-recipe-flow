# 配方包契约

## 目录

```text
~/.hanako/recipes/<recipe-id>/
  SKILL.md
  assets/<name>.card.html
  assets/<name>.sample.json        # 可选：示例状态
  references/<longer-guidance>.md  # 可选：长规则
```

`<recipe-id>` 用短横线小写英文，例如 `quiet-ledger`、`order-dataflow`。
建包前先检查同名目录；存在就更新，不要建两个近义配方。

## frontmatter

```yaml
---
name: <recipe-id>
description: "一句话写清做什么、什么时候用；把用户可能说的触发词放进去。"
profile: card-skill
default-enabled: true
recipe-type: visual
keywords: 关键词1, 关键词2
---
```

- `profile: card-skill` 是配方身份，不能省。
- `recipe-type`：`visual`（界面、版式、图形）或 `structure`（架构、数据流、时序、ER、部署）。
- `keywords`：供配方工坊选配打分，写用户会说的词，不写文件名。
- 不写 `version`；Hana 用包哈希识别更新。

## 模板

一个完整 HTML 文档，带可读 `<title>`，至少包含：

```html
<script type="application/json" data-card-manifest>
{
  "spec": "1.0",
  "stateSchema": {
    "type": "object",
    "properties": { "title": { "type": "string" }, "body": { "type": "string" } },
    "required": ["title", "body"]
  }
}
</script>
<script type="application/json" data-card-state>
{ "title": "示例标题", "body": "示例正文" }
</script>
```

- `stateSchema.properties` 会被工坊识别为可用字段，`required` 会成为必填字段。
- `data-card-state` 的整份对象会替换模板默认状态；不是合并。
- 模板被复制进卡片实例时，同目录媒体不会自动跟随；需要图片就在卡片包里放好或内联。
- 状态控制在 64 KiB 以内；卡片实例之间不共享 `localStorage`。

## 渲染与能力边界

- 不依赖 Hana 专有桥接也能读出完整快照；能力缺失时给出可读降级，而不是空白。
- 不引用外部 URL；离线打开也必须完整。
- 需要宿主能力时，在 `toolBindings` 里声明工具意图，不写死私有接口。

## 安装

安装走 Hana 的 `extension_manager`，不要让 Agent 直接写 `~/.hanako/skills` 或
`~/.hanako/recipes`：

```json
{
  "kind": "recipe",
  "action": "install",
  "source": { "type": "local", "path": "<absolute path to the prepared Recipe directory>" }
}
```

返回 `awaiting_confirmation` 时先给用户看摘要并等确认；确认后再用
`action: "confirm"` 和返回的 `stagedId` 完成安装。安装成功与启用是两件事，
按用户要求再用 `enable` / `disable`。
