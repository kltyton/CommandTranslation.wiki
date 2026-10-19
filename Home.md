# Command Translation

指令翻译的兼容文档，面向模组开发者、资源包作者和整合包维护者。

Compatibility documentation for mod developers, resource-pack authors and modpack maintainers.

## Guides

- [中文：兼容指南](Compatibility-zh-CN)
- [English: Compatibility Guide](Compatibility-en-US)
- [语言键参考 / Translation Key Reference](Reference)

普通物品、方块、生物和已有注册表名称优先复用模组原有翻译。只有需要补充命令别名、命名空间名称或具体用途时，才添加本项目词条。英文命令和原始 ID 继续保留。

Existing mod translations supply ordinary item, block, entity and registry names. Add Command Translation keys for command aliases, namespace names and contextual help where needed. English commands and original IDs remain available.

```mermaid
flowchart LR
    M["Mod translations / 模组已有翻译"] --> N["Names / 名称"]
    L["Language extensions / 语言扩展"] --> A["Aliases and help / 别名与说明"]
    N --> C["Client input and tooltips / 客户端输入与提示"]
    A --> C
    C --> S["Original command sent to server / 服务端收到原始命令"]
```

## Links

[Source](https://github.com/kltyton/CommandTranslation) · [Issues](https://github.com/kltyton/CommandTranslation/issues) · [Configuration](https://github.com/kltyton/CommandTranslation#配置)
