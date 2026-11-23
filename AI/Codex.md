# 模型本地接入

1. 在.codex根目录下，创建一个.env文件，内容如下。

   ```
   HTTP_PROXY="http://127.0.0.1:7897"
   HTTPS_PROXY="http://127.0.0.1:7897"
   NO_PROXY="localhost,127.0.0.1,::1"
   ```

   注意：IP 和 端口要与VPN匹配。





# 问题

## 加载认证失败

![](D:\Project\Knowledge-Burger\Picture\AI\codex\加载认证失败.png)

**原因**：

加载了之前登录缓存。



**解决办法**：

**退出截图里的 CLI 界面，在同一个 PowerShell 里先启动一个独立进程。** 我核对了你这版 `0.167.0`，支持 `--no-daemon`，可以避开现有的共享后台服务。

```
Remove-Item Env:CODEX_HOME -ErrorAction SilentlyContinue
codex --no-daemon -c 'cli_auth_credentials_store="file"'
```

进去后用 `/status` 看 `Account`。**如果已经是你的账号，跳过下一步。** 这说明默认目录的文件凭据可以正常使用，而普通启动连到的后台服务仍显示旧账号。

**如果独立进程里还是旧账号，退出 CLI，再用官方命令清除这份文件凭据并重新登录。**

```
codex -c 'cli_auth_credentials_store="file"' logout
codex -c 'cli_auth_credentials_store="file"' login
codex --no-daemon -c 'cli_auth_credentials_store="file"'
```

在浏览器授权页确认选中你的账号。登录后用 `/status` 核对，再实际发一条消息。你之前遇到过 CLI 登录后桌面版掉线，所以也在桌面版发一条确认。

**验证成功后**，在 `C:\Users\24218\.codex\config.toml` 的顶层设置 `cli_auth_credentials_store = "file"`。如果普通 `codex` 仍显示旧账号，而 `codex --no-daemon` 显示你的账号，就先用 **`codex --no-daemon`** 启动。它仍使用原来的 `.codex`，换项目目录也会复用这份新凭据。





张行行