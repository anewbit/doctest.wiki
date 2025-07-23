## 什么是 Coze Studio
[Coze Studio](https://www.coze.cn/home) 是一站式 AI Agent 开发工具。它提供各种最新的大语言模型和工具，多种开发模式和框架，为你提供从开发到部署最便捷的 AI Agent 开发环境。数千家企业和数百万开发者正在使用 Coze Studio。

* **提供 AI Agent 开发所需的所有核心技术**：Prompt、RAG、Plugin、Workflow、UI Builder，让开发者专注于创造 AI 核心价值。
* **即开即用，以最低成本开发专业 AI Agent**：Coze Studio 为开发者提供了强大的应用模板和编排框架，让你快速构建各种 AI Agent，将想法变为现实。Coze Studio 支持集成各种火山引擎资源，让你的 AI Agent 轻松实现快速扩展。

Coze Studio 是字节跳动下一代 AI Agent 开发平台 **Coze** 的**开源版本**。通过 Coze Studio 提供的可视化设计和编排工具，开发者可以通过零代码或低代码的方式快速构建和调试智能体、应用和工作流，实现强大的 AI 应用开发和更加定制化的业务逻辑。它是为非编程用户构建低代码 AI 产品的理想选择。Coze Studio 致力于降低 AI Agent 开发和应用的门槛，鼓励社区共建共享，帮助你在 AI 领域更深入地探索和实践。

Coze Studio 后端采用 Golang 开发，前端采用 React + TypeScript。整体架构基于微服务，遵循领域驱动设计（DDD）原则。为开发者提供高性能、高扩展性、易二次开发的底层框架，帮助开发者应对复杂的业务需求。

## Coze Studio 能做什么

通过 Coze 提供的可视化设计和编排工具，你可以通过零代码或低代码的方式，快速构建基于大语言模型的各种 AI 项目，满足个性化需求，实现商业价值。

* **搭建智能体**：智能体是基于对话的 AI 项目，通过对话接收用户输入，自动通过大语言模型调用插件或工作流执行用户指定的业务流程，并生成最终回复。智能客服、虚拟伴侣、个人助手、英语家教是智能体的典型应用场景。
* **搭建 AI 应用**：应用是指使用大语言模型技术开发的程序。在 Coze 中搭建的 AI 应用具有完整的业务逻辑和可视化用户界面，是独立的 AI 项目。通过 Coze 开发的 AI 应用具有明确的输入和输出，可以按照既定的业务逻辑和流程完成一系列简单或复杂的任务，例如 AI 搜索、翻译工具、饮食记录等。
* **搭建工作流**：Coze 的工作流功能可用于处理逻辑复杂、稳定性要求高的任务流。Coze 提供了大量灵活可组合的节点，包括大语言模型（LLM）、自定义代码、判断逻辑等。无论你是否有编程背景，都可以通过拖拽快速搭建工作流。例如，创建一个撰写行业研究报告的工作流，让智能体撰写一份 20 页的报告。

## 快速开始
参考[快速开始](https://github.com/coze-dev/coze-studio/wiki/2.-快速开始)，了解如何获取并部署 Coze Studio 社区版，快速构建项目、体验 Coze Studio 社区版。
## 功能清单
<table>
        <thead>
            <tr>
                <th>功能模块</th>
                <th>功能点</th>
                <th>商业版</th>
                <th>社区版</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td rowspan="1">搭建智能体</td>
                <td>编排、发布、管理智能体</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td rowspan="1">搭建应用</td>
                <td>通过工作流搭建业务逻辑</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td rowspan="1">搭建工作流</td>
                <td>创建、修改、发布、管理工作流</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td rowspan="2">插件等开发资源</td>
                <td>插件、知识库、数据库、提示词</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td>音色、卡片、音视频通话等</td>
                <td>✔️</td>
                <td>-</td>
            </tr>
            <tr>
                <td rowspan="1">企业与团队空间</td>
                <td>企业团队管理、多人协作、SSO 等特性</td>
                <td>✔️</td>
                <td>-</td>
            </tr>
            <tr>
                <td rowspan="3">API 与 SDK</td>
                <td>OpenAPI</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td>Chat SDK</td>
                <td>✔️</td>
                <td>✔️</td>
            </tr>
            <tr>
                <td>Realtime 等 SDK、API</td>
                <td>✔️</td>
                <td>-</td>
            </tr>
        </tbody>
    </table>