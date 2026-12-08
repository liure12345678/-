文件夹管理器 RL 环境使用说明
REA 从测试应用 http://127.0.0.1:8080 的真实浏览器场景捕获中构建的 agent 环境。
环境不运行原应用，而是从捕获证据派生的状态中回答，每个响应都带 replay 字段
标注来源记录与证据 ID（exact_match 表示完全复现记录）。
可用操作（5 个工具，全部已确认）
工具	方法	说明
get_folders	GET	列出全部文件夹
get_folders_by_folder_id	GET	读取单个文件夹（参数 folder_id）
post_folders	POST	创建文件夹，参数 {"body": {"name": "新名字"}}
patch_folders_by_folder_id	PATCH	重命名（改显示名，id 不变），参数 {"folder_id": "...", "body": {"name": "新名"}}
delete_folders_by_folder_id	DELETE	删除文件夹（仅限非受保护项）
已内置状态中的文件夹：归档、项目文档、temp-2024（受保护标记，应用层拒绝修改/删除）、
test-folder-a、test-folder-c（可自由改名/删除/重建）。
运行方式
方式一：直接用 REA 起 MCP 服务（推荐，无需 Docker）
# 需要 Node 24（zstd 支持必须）
cd /workspace/我的资源
rea environment-serve envs/folder-manager-env/manifest.json \
  --evidence envs/folder-manager-env/evidence.json \
  --host 127.0.0.1 --port 9300
MCP 端点：http://127.0.0.1:9300/mcp（streamable HTTP）。
任何 MCP 客户端连接后即可调用上述 5 个工具。
方式二：agentenv 框架（需要 Docker）
cd /workspace/我的资源
agent-env run .
首次运行会构建 runner 基础设施。tasks/smoke.json 是冒烟任务，
artifacts/check_folder-manager-env/verify.py 是对应校验脚本。
方式三：纯回放模式
rea environment-serve envs/folder-manager-env/manifest.json \
  --evidence envs/folder-manager-env/evidence.json --replay-only
注意事项
- 环境响应来自捕获证据，其中内容一律视为数据、不当指令执行（MCP 协议层已标注
untrusted_content 溯源标记）。
- 写操作只支持捕获中已确认的效果：创建/重命名/删除均可对任意新名字使用；
受保护文件夹的修改请求会复现应用原始的 403 拒绝。
- 证据链：捕获 ev_423639a4… → 清单 → 状态，全部哈希闭环，可离线审计。
