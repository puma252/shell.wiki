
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

```mermaid

graph TD
    A[MCP客户端] <--> B[MCP服务器] 
    A[MCP客户端] <--> C[大模型] 
    A --包含--> C{大模型}
    B --> D{工具}
    B --> E{采样}

```