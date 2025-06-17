扣子罗盘提供多语言 SDK（Go、Python 和 Node.js），支持开发者通过标准化接口集成 Trace 数据上报。SDK 提供 PAT（个人访问令牌）和 JWT（OAuth 2.0）等多种鉴权协议，确保与扣子罗盘服务的安全高效交互。
## 扣子罗盘 SDK
扣子罗盘 SDK 支持集成 Eino 和 Langchain 框架，快速实现 AI 应用的接入和数据上报。同时，也支持通过使用扣子罗盘的 API 以更加灵活的方式进行数据上报。
| **SDK**  | **下载地址** | **使用说明** |
| --- | --- | --- |
| 扣子罗盘 SDK for Go | [https://github.com/coze-dev/cozeloop-go](https://github.com/coze-dev/cozeloop-go) | [快速开始](unknown) |
| 扣子罗盘 SDK for Python | https://github.com/coze-dev/cozeloop-python | [快速开始](unknown) |
| 扣子罗盘 SDK for Node.js | https://github.com/coze-dev/cozeloop-js | [快速开始](unknown) |

扣子罗盘三个语言的 [SDK](https://loop.coze.cn/open/docs/cozeloop/sdk) 均适用于商业版和社区版。对于社区版，开发者只需要初始化时修改以下配置：

| **参数** | **说明** |
| --- | --- |
| `APIBaseURL` | 扣子罗盘社区版部署的后端地址。 |
| `WorkspaceId` | 扣子罗盘社区版中已创建的空间 ID。可以参考 [SDK授权](https://loop.coze.cn/open/docs/cozeloop/authentication-for-sdk) 获取。 |
| `APIToken` | 扣子罗盘社区版中生成的个人令牌。可以参考 [SDK授权](https://loop.coze.cn/open/docs/cozeloop/authentication-for-sdk) 获取。 |
## Go SDK
参考以下示例代码，使用**扣子罗盘社区版**初始化客户端，并调用 API 上报 Trace。
```Go
package main

import (
        "context"

        "github.com/coze-dev/cozeloop-go"
)

func main() {
        // 创建client
        client, err := cozeloop.NewClient(
                cozeloop.WithAPIBaseURL("http://localhost:8888"), // 开源服务部署Host:Port
                cozeloop.WithAPIToken("your api token"),                        // 在账号设置内可以申请
                cozeloop.WithWorkspaceID("your workspace id"),                     // 在URL中获得空间ID
                cozeloop.WithPromptTrace(true),
        )
        if err != nil {
                panic(err)
        }

        // 直接调用api
        ctx, span := client.StartSpan(context.Background(), "first_span", "custom")
        span.Finish(ctx)

        // 程序退出前，需要调用Close方法，否则可能造成trace数据上报丢失。Close后无法再执行任何操作。
        client.Close(ctx)
}
```

## Python SDK
参考以下示例代码，使用**扣子罗盘社区版**初始化客户端，并调用 API 上报 Trace。
```Python
import cozeloop
import os

if __name__ == "__main__":
    # 设置相关环境变量
    os.environ["COZELOOP_WORKSPACE_ID"] = "your workspace id"
    os.environ["COZELOOP_API_TOKEN"] = "your api token"
    os.environ["COZELOOP_API_BASE_URL"] = "http://localhost:8888"
    
    # 创建client
    client = cozeloop.new_client()

    # 通过client调用api
    span = client.start_span("first_span", "custom")
    span.finish()

    # 程序退出前，需要调用Close方法，否则可能造成trace数据上报丢失。Close后无法再执行任何操作。
    cozeloop.close()
```

## Node.js SDK
参考以下示例代码，使用**扣子罗盘社区版**初始化客户端，并调用 API 上报 Trace。
```TypeScript
import { cozeLoopTracer } from '@cozeloop/ai';

cozeLoopTracer.initialize({
  /** workspace id, use process.env.COZELOOP_WORKSPACE_ID when unprovided */
  workspaceId: 'your workspace id',
  apiClient: {
    baseURL: 'http://localhost:8888',
    token: 'your api token',
  },
});
```

