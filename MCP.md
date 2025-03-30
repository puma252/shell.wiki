
```mermaid 
graph TD
    A[MCP客户端] <--> B[MCP服务器]
    A --> C{大模型}
    A --> D{采样}
    B --> E{工具}
    B --> F{上下文}
    E <--> G{输出/输入}
    F <--> G
```