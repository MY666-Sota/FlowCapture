# FlowCapture

FlowCapture 是一个面向浏览器自动化演示的项目，围绕页面交互、执行验证、录制和结果处理组织相关模块。

## 项目内容

- **连接与执行**：包含浏览器直连协议、网关和传输相关代码。
- **验证与状态**：包含项目模型、状态存储、执行结果验证和受控修复策略的部分实现。
- **录制处理**：包含录制流水线、录制结果封装及相关测试文件。

## 目录

| 路径 | 内容 |
|---|---|
| `backend/cmd/` | 服务程序入口 |
| `backend/internal/direct/` | 直连协议和网关 |
| `backend/internal/directtransport/` | 直连传输与结果校验 |
| `backend/internal/model/` | 项目、证据及执行相关数据模型 |
| `backend/internal/orchestrator/`、`executor/` | 执行验证、录制与结果处理 |

## 当前状态

仓库内容正在分批整理，目前仅包含项目的一部分。部分依赖、配置和功能尚未加入；当前版本未经完整构建与运行验证，暂不提供安装或部署步骤。

## 来源与许可证

本仓库基于团队项目 [Cascade DemoOps Engine](https://github.com/Jonathan-Zhang-0423/cascade_demo_ops) 的公开代码整理，保留原项目的许可证与版权声明。许可证详见 [LICENSE](LICENSE)。
