# 1.listen tcp 127.0.0.1:11434: bind: An attempt was made to access a socket in a way forbidden by its access permissions.

该错误常见于 Windows 启动 **Ollama** 时，通常是 `11434` 端口被系统保留（如 Hyper-V / WSL2 / Docker 占用动态端口范围），或网络服务异常导致绑定受限。可按以下步骤依次排查： [[1](https://github.com/ollama/ollama/issues/9444), [2](https://github.com/ollama/ollama/issues/2627), [3](https://www.forasp.cn/html/3192.html)]

1. 重启主机网络服务（HNS）

以**管理员身份**打开命令提示符（CMD），依次执行： [[1](https://github.com/ollama/ollama/issues/2627)]

cmd

```
net stop hns
net start hns
```

 

完成后重新启动 Ollama 或运行 `ollama serve`。 [[1](https://github.com/ollama/ollama/issues/2627)]

2. 检查端口占用与系统保留范围

- 查看 `11434` 是否被其他进程占用：

  cmd

  ```
  netstat -ano | findstr 11434
  ```

   

- 查看 Windows 排除/保留的端口范围：

  cmd

  ```
  netsh int ipv4 show excludedportrange protocol=tcp
  ```

   

  如果 `11434` 落在某个保留段内，可尝试将其加入排除列表（需管理员权限）或重启电脑释放占用。

   [[1](https://github.com/ollama/ollama/issues/9444), [2](https://www.forasp.cn/html/3192.html)]

- 更换 Ollama 监听端口

若端口持续受限，可通过环境变量改用其他端口（例如 `11435`）： [[1](https://github.com/ollama/ollama/issues/9444)]

1. 在系统环境变量中添加 `OLLAMA_HOST`，值为 `127.0.0.1:11435`。
2. 重启 Ollama 服务，后续调用客户端也需对应改为 `11435` 端口。 [[1](https://github.com/ollama/ollama/issues/9444)]
3. 检查虚拟化与防火墙干扰

- 如果刚开启或更新了 **Docker Desktop、WSL2、Hyper-V**，端口冲突概率较高，可尝试重启相关服务或电脑。
- 检查防火墙或安全软件是否拦截了 `ollama.exe` 的本地网络绑定。

# 2.Error: listen tcp 127.0.0.1:11434: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.

该错误说明 **Ollama 的默认端口 `11434` 已被占用**，最常见的原因是后台已经有一个 Ollama 服务在运行，而你又在终端执行了 `ollama serve`。 [[1](https://automatalabs.ca/blog/ollama-port-11434-already-in-use-windows/?srsltid=AYCX9vLtpQl9IkICpKVbHnAhddssc1d0wEQNg9mVm8yqlIG-Hn-fqT2t), [2](https://juejin.cn/post/7560649120610123828), [3](https://www.cnblogs.com/geekbruce/articles/18928022), [4](https://www.coder000.com/post/ollama-serve-bind-only-one-usage-of-each-socket-address-11434)]

你可以按以下方法处理：

1. 直接使用已运行的服务（最简单）

Windows 安装 Ollama 后通常会自动在后台启动并占用 `11434` 端口。无需再手动输入 `ollama serve`，直接打开新终端运行 `ollama run 模型名` 或调用 `http://127.0.0.1:11434` 即可。 [[1](https://github.com/datawhalechina/handy-ollama/blob/main/docs/C2/2. Ollama 在 Windows 下的安装与配置.md), [2](https://automatalabs.ca/blog/ollama-port-11434-already-in-use-windows/?srsltid=AYCX9vLtpQl9IkICpKVbHnAhddssc1d0wEQNg9mVm8yqlIG-Hn-fqT2t)]

2. 退出后台程序后重新启动

如果你想在终端查看日志或重新启动服务：

1. 在 Windows 任务栏右下角找到 **Ollama 图标**，右键点击并选择 **Quit**。

2. 如果仍提示占用，打开 CMD 或 PowerShell 查看占用进程：

   cmd

   ```
   netstat -aon | findstr 11434
   ```

     

3. 记下最后一列的 **PID**，结束对应进程（将 `<PID>` 替换为实际数字）：

   cmd

   ```
   taskkill /F /PID <PID>
   ```

     

4. 重新运行 `ollama serve`。 [[1](https://blog.csdn.net/MurphyStar/article/details/138966626), [2](https://automatalabs.ca/blog/ollama-port-11434-already-in-use-windows/?srsltid=AYCX9vLtpQl9IkICpKVbHnAhddssc1d0wEQNg9mVm8yqlIG-Hn-fqT2t)]

5. 修改监听端口（需同时启动多个实例时）

如果确实需要并行运行另一个服务，可通过设置环境变量 `OLLAMA_HOST` 更换端口（例如 `127.0.0.1:11500`）： [[1](https://automatalabs.ca/blog/ollama-port-11434-already-in-use-windows/?srsltid=AYCX9vLtpQl9IkICpKVbHnAhddssc1d0wEQNg9mVm8yqlIG-Hn-fqT2t), [2](https://www.coder000.com/post/ollama-serve-bind-only-one-usage-of-each-socket-address-11434)]

- **临时生效（当前终端）**：

  cmd

  ```
  set OLLAMA_HOST=127.0.0.1:11500
  ollama serve
  ```

    

- **永久生效**：在 Windows 系统环境变量中添加或修改 `OLLAMA_HOST` 为 `127.0.0.1:11500`，之后客户端连接地址也需改为对应的新端口