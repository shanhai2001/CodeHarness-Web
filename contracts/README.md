# API 契约快照

`openapi.json` 由后端导出，前端只消费公开 REST/SSE 契约。

更新方式：

```bash
# 1. 在后端仓库导出快照
python scripts/export_openapi.py --output /tmp/codeharness-openapi.json

# 2. 在前端仓库更新契约
cp /tmp/codeharness-openapi.json contracts/openapi.json
```

两个步骤可以由不同人员、在不同目录或不同机器上完成；前端构建不读取后端源码。

SSE 事件不属于 OpenAPI。前端事件消费以 `src/hooks/useAgentConversation.ts` 和 `src/types/index.ts` 为准，并应由后端事件测试保障。
