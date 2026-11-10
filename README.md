# SSH Connector 图形化终端

用 Tauri、Rust 和 Vue 管理 SSH 会话与终端。

## 项目结构

| 入口 | 负责什么 |
| --- | --- |
| [src/components/Terminal.vue](src/components/Terminal.vue) | 前端终端 |
| [src/utils/ssh.ts](src/utils/ssh.ts) | 前端调用封装 |
| [src-tauri/src/main.rs](src-tauri/src/main.rs) | Tauri 命令入口 |
| [src-tauri/src/ssh_manager.rs](src-tauri/src/ssh_manager.rs) | SSH 连接和会话 |
| [src-tauri/src/safe_storage.rs](src-tauri/src/safe_storage.rs) | 凭据存储 |
| [src-tauri/src/ai_service.rs](src-tauri/src/ai_service.rs) | AI 预留接口 |

## 运行与验证

准备 Node、Rust 和 Tauri 工具链，按 package.json 安装并执行开发脚本。使用自有测试主机验证。

## 继续阅读

- [原项目说明与操作细节](README-REFERENCE.md)
