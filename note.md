# note

## op

> 上游合并后目录已重构：`rhino_mcp_server/` → `server/`，`rhino_mcp_plugin/` → `plugin/`，版本 0.3.2

```bash
cd server
uv venv
.venv/Scripts/activate
uv pip install -e .

# 开发调试（等价于 ./dev.sh）
uv run mcp dev main.py:mcp
```

```bash
# 启动（默认 streamable-http on 0.0.0.0:12003，端点 /mcp）
$env:RHINO_MCP_TIMEOUT = "180"
uv run rhinomcp
```

客户端配置（默认 streamable-http）：

```json
{
  "mcpServers": {
    "rhino": {
      "url": "http://127.0.0.1:12003/mcp"
    }
  }
}
```

#### 传输与端口

两个端口别混淆：

| 端口 | 方向 | 变量 |
| --- | --- | --- |
| 12003 | MCP 客户端 → server | `RHINO_MCP_HTTP_PORT` |
| 1999 | server → Rhino 插件桥接 | `RHINO_MCP_PORT` |

可用环境变量覆盖：

```powershell
$env:RHINO_MCP_TRANSPORT = "streamable-http"   # 默认；"stdio" 切回管道模式
$env:RHINO_MCP_HTTP_HOST  = "0.0.0.0"          # 默认
$env:RHINO_MCP_HTTP_PORT  = "12003"            # 默认
$env:RHINO_MCP_HTTP_ALLOW_REMOTE = "1"         # 静默非 loopback 的安全警告
```

切到 stdio 时客户端改为：

```json
{
  "mcpServers": {
    "rhino": { "command": "uvx", "args": ["rhinomcp"] }
  }
}
```

> 监听 `0.0.0.0` 会把可执行任意代码的工具暴露到网络，启动时会打印警告。
> 仅本机访问时建议 `RHINO_MCP_HTTP_HOST=127.0.0.1`。

验证：

```bash
curl -N http://127.0.0.1:12003/mcp -H "Accept: application/json, text/event-stream" ^
  -H "Content-Type: application/json" ^
  -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2024-11-05\",\"capabilities\":{},\"clientInfo\":{\"name\":\"t\",\"version\":\"1\"}}}"
```

### plugin

#### 卸载旧版

Rhino 运行时会锁定 `.rhp`，必须先停桥接并关闭 Rhino。

```bash
# 1. Rhino 命令行停掉 TCP 桥接
mcpstop
# 2. 完全退出 Rhino

# 3. 卸载（二选一）
yak uninstall rhinomcp

# 或在 Rhino 中：Tools → Package Manager → 搜索 rhinomcp → Uninstall
```

```powershell
# 确认已卸载（应无输出或不含 rhinomcp）
yak list

# 兜底：清理残留加载项
Remove-Item "$env:APPDATA\McNeel\Rhinoceros\8.0\Plug-ins\rhinomcp*" -Recurse -Force
```

#### 安装新版

```bash
# 从 Yak 服务器装（推荐）
yak install rhinomcp
# 或 Rhino 中：Tools → Package Manager → 搜索 rhinomcp → Install
```

安装路径说明：

- Yak 服务器上的包按 `rh8_17` 分发，**Rhino 8.15 及以下**装不了（报 `No compatible
  distribution found`），需走下面的本地构建。
- 本仓库 `plugin/rhinomcp.csproj` 已改为引用本地 Rhino 目录的程序集（而非 NuGet 的
  RhinoCommon/Grasshopper），因此可离线构建，产物标记为本机版本 `rh8_15`。
  路径写死在 csproj 的 `RhinoSystemDir` / `GrasshopperDir`，换机器用 `-p:` 覆盖。

本地构建安装（已实测通过，Rhino 8.15.25019.13001）：

```powershell
cd plugin

# 1. 编译（离线还原，忽略 NU1900 警告）
dotnet build rhinomcp.sln -c Release --nologo --verbosity minimal

# 2. 组装平铺布局的打包目录
if (Test-Path dist) { Remove-Item dist -Recurse -Force }
New-Item -ItemType Directory -Path dist -Force | Out-Null
Copy-Item "bin\Release\net8.0\*.dll"     "dist\"
Copy-Item "bin\Release\net8.0\*.rhp"     "dist\"
Copy-Item "bin\Release\net8.0\rhinomcp.runtimeconfig.json" "dist\"
Copy-Item "bin\Release\net8.0\rhinomcp.deps.json"          "dist\"
Copy-Item "manifest.yml" "dist\"

# 3. 打包并安装（Rhino 必须已完全退出）
cd dist
yak build
yak install rhinomcp-0.3.2-rh8_15-any.yak
```

> [!IMPORTANT]
> **必须用平铺布局**，不能照搬上游 CI 的 `dist/net8.0/` 子目录结构。Rhino 8.15 的插件
> 扫描器不递归子目录，放在 `net8.0/` 下会导致 `.rhp` 不被加载、`mcpstart` 报
> Unknown command（8.17+ 才支持该布局）。另需一并带上 `runtimeconfig.json` 和
> `deps.json`，.NET 8 插件宿主解析依赖时要用到，而上游 CI 未包含这两个文件。

#### 验证

```bash
# 重启 Rhino 后
mcpversion   # 应显示 0.3.2
mcpstart     # 每个会话一次
```

若 `mcpstart` 仍为 Unknown command，用 `PlugInManager` 查看 rhinomcp 是 Loaded
还是 Load-protected（被加载保护拦截则需在管理器中放行）。

> server 与 plugin 需配套：新版 server 依赖 `get_document_summary` / `get_objects` 等
> 仅 0.3.2+ 插件才支持的命令，只升一端会导致调用失败。

### pypi

```powershell
htpasswd -c .htaccess admin
#123123

docker run --name pypiserver -d  -p 8086:8080 -v e:\docker\pypiserver\packages:/data/packages -v e:\docker\pypiserver\.htaccess:/data/.htaccess pypiserver/pypiserver:v2.3.2   run -o -P /data/.htaccess /data/packages
```

### 同步上游

```bash
git fetch upstream
git merge upstream/main
```
