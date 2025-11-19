# 创建项目结构

参考 [docs.langchain / application-structure](https://docs.langchain.com/oss/javascript/langgraph/application-structure#file-structure) 创建项目结构

<img width="1720" height="1047" alt="image" src="https://github.com/user-attachments/assets/b5943929-2481-429d-8d1e-7e518d63bedb" />


# LangSmith 环境变量

项目环境变量配置了 LangSmith 相关参数后可以在 LangSmith 中查看 agent 的调用情况

```env
# LangSmith
LANGSMITH_TRACING=
LANGSMITH_ENDPOINT=
LANGSMITH_API_KEY=
LANGSMITH_PROJECT=
```
<img width="1727" height="967" alt="image" src="https://github.com/user-attachments/assets/626a3d92-c526-411b-a926-bd56976863a0" />

# LangSmith Studio

在项目的根目录创建 `langgraph.json` 

```json
{
  "dependencies": ["."],
  "graphs": {
    "my_agent": "./src/ai/agent/index.ts:agent"
  },
  "env": {
    "LANGSMITH_API_KEY": "you key",
    "OPENAI_API_KEY": "you api key"
  }
}
```

执行 `npx @langchain/langgraph-cli dev` 启动 LangSmith Studio

<img width="1126" height="403" alt="image" src="https://github.com/user-attachments/assets/905f29f3-9e13-4688-ad49-4065495e615a" />


