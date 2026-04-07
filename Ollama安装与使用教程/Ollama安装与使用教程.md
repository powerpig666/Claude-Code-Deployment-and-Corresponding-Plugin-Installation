# Ollama 安装与使用教程

## 目录
- [一、背景知识](#一背景知识)
- [二、安装指南](#二安装指南)
- [三、基础使用](#三基础使用)
- [四、高级配置](#四高级配置)
- [五、常见问题](#五常见问题)
- [六、参考资源](#六参考资源)

---

## 一、背景知识

### 1.1 什么是 Ollama？

Ollama 是一个开源的本地大语言模型运行平台，允许用户在个人电脑上轻松部署和运行各种开源 LLM 模型。

### 1.2 为什么使用 Ollama？

- **本地化运行**：无需联网，保护隐私
- **易于安装**：一键式安装，配置简单
- **丰富模型**：支持 Llama 3、Mistral、Gemma 等多种模型
- **轻量高效**：资源占用低，普通电脑即可运行
- **API 支持**：提供 REST API，方便集成开发

### 1.3 系统要求

| 操作系统 | 最低配置 | 推荐配置 |
|---------|---------|---------|
| Windows | Windows 10+ | Windows 10/11 |
| macOS | macOS 11+ | macOS 12+ |
| Linux | 现代 Linux 发行版 | Ubuntu 20.04+ |
| 内存 | 8GB RAM | 16GB+ RAM |
| 存储 | 10GB 可用空间 | 50GB+ 可用空间 |
| GPU (可选) | - | NVIDIA GPU (CUDA) |

---

## 二、安装指南

### 2.1 Windows 安装

#### 步骤 1：下载安装包

访问 Ollama 官网：https://ollama.com/

点击 "Download for Windows" 下载安装程序。

#### 步骤 2：安装

1. 双击下载的 `OllamaSetup.exe`
2. 按照安装向导完成安装
3. 安装完成后会自动启动 Ollama

#### 步骤 3：验证安装

打开 PowerShell 或命令提示符，输入：

```bash
ollama --version
```

如果显示版本号，说明安装成功。

### 2.2 macOS 安装

#### 步骤 1：下载安装包

访问 Ollama 官网：https://ollama.com/

点击 "Download for macOS" 下载安装程序。

#### 步骤 2：安装

1. 打开下载的 `.dmg` 文件
2. 将 Ollama 拖拽到 Applications 文件夹
3. 从 Applications 启动 Ollama

#### 步骤 3：验证安装

打开终端，输入：

```bash
ollama --version
```

### 2.3 Linux 安装

#### 步骤 1：使用一键安装脚本

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

#### 步骤 2：启动 Ollama 服务

```bash
sudo systemctl enable ollama
sudo systemctl start ollama
```

#### 步骤 3：验证安装

```bash
ollama --version
```

---

## 三、基础使用

### 3.1 拉取模型

#### 常用模型列表

| 模型名称 | 描述 | 推荐配置 |
|---------|------|---------|
| llama3 | Meta 最新模型 | 8GB+ RAM |
| llama3:70b | 大参数版本 | 32GB+ RAM |
| mistral | 轻量高效 | 8GB RAM |
| gemma | Google 开源模型 | 8GB+ RAM |
| codellama | 代码专用模型 | 16GB+ RAM |

#### 拉取模型命令

```bash
ollama pull llama3
ollama pull mistral
ollama pull gemma:2b
```

#### 查看已安装模型

```bash
ollama list
```

### 3.2 运行模型

#### 交互式对话

```bash
ollama run llama3
```

进入对话后，直接输入问题即可：

```
>>> 你好，请介绍一下你自己
```

#### 单次查询

```bash
ollama run llama3 "解释一下什么是机器学习"
```

#### 退出对话

输入 `/bye` 或按 `Ctrl+D` 退出。

### 3.3 模型管理

#### 删除模型

```bash
ollama rm llama3
```

#### 复制模型

```bash
ollama cp llama3 my-llama3
```

#### 查看模型信息

```bash
ollama show llama3
```

---

## 四、高级配置

### 4.1 Modelfile 自定义模型

#### 创建 Modelfile

创建一个名为 `Modelfile` 的文件：

```
FROM llama3

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 4096

SYSTEM "你是一个专业的技术助手，回答要简洁准确。"
```

#### 构建自定义模型

```bash
ollama create my-assistant -f Modelfile
```

#### 运行自定义模型

```bash
ollama run my-assistant
```

### 4.2 API 使用

#### 启动 API 服务

Ollama 默认在 `http://localhost:11434` 提供 API 服务。

#### 使用 curl 测试

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "为什么天空是蓝色的？"
}'
```

#### Python 示例

```python
import requests

response = requests.post('http://localhost:11434/api/generate', json={
    'model': 'llama3',
    'prompt': '写一个 Python 排序函数',
    'stream': False
})

print(response.json()['response'])
```

### 4.3 环境变量配置

| 环境变量 | 说明 | 默认值 |
|---------|------|-------|
| OLLAMA_HOST | API 服务地址 | 0.0.0.0:11434 |
| OLLAMA_MODELS | 模型存储目录 | ~/.ollama/models |
| OLLAMA_KEEP_ALIVE | 模型保持时间 | 5m |
| OLLAMA_NUM_PARALLEL | 并发数 | 1 |

Windows 设置环境变量：

```powershell
$env:OLLAMA_HOST = "0.0.0.0:11434"
```

Linux/macOS 设置环境变量：

```bash
export OLLAMA_HOST=0.0.0.0:11434
```

---

## 五、常见问题

### 5.1 安装相关

**Q: 安装后无法启动 Ollama？**

A: 尝试以下步骤：
1. 重启电脑
2. 以管理员身份运行
3. 检查防火墙设置
4. 查看日志文件：`~/.ollama/logs/`

**Q: 下载模型速度很慢？**

A: 解决方案：
1. 使用镜像源
2. 检查网络连接
3. 使用代理（如需要）

### 5.2 使用相关

**Q: 模型运行太慢怎么办？**

A: 优化建议：
1. 使用更小的模型（如 gemma:2b）
2. 减少上下文长度
3. 如果有 GPU，确保启用 GPU 加速
4. 关闭其他占用资源的程序

**Q: 如何更改模型存储位置？**

A: 设置 `OLLAMA_MODELS` 环境变量：

```bash
export OLLAMA_MODELS=/path/to/new/location
```

### 5.3 技术问题

**Q: 如何查看 Ollama 日志？**

A: 日志位置：
- Windows: `%USERPROFILE%\.ollama\logs\`
- macOS: `~/.ollama/logs/`
- Linux: `~/.ollama/logs/`

**Q: Ollama 支持哪些 GPU？**

A: 当前支持：
- NVIDIA GPU (CUDA)
- Apple Silicon (Metal)
- AMD GPU (ROCm，Linux)

---

## 六、参考资源

### 6.1 官方资源

- **官方网站**: https://ollama.com/
- **GitHub 仓库**: https://github.com/ollama/ollama
- **模型库**: https://ollama.com/library

### 6.2 视频教程

- **Ollama 与 Claude Code 部署**: https://www.bilibili.com/video/BV12zSfBeEx7/

### 6.3 中文教程

- **知乎使用教程**: https://zhuanlan.zhihu.com/p/704951717

### 6.4 相关工具

- **OpenWebUI**: 美观的 Web 界面
- **LangChain**: LLM 应用开发框架
- **LlamaIndex**: 数据框架

---

## 附录

### 快捷命令速查表

| 命令 | 说明 |
|-----|------|
| `ollama list` | 列出已安装模型 |
| `ollama pull <model>` | 拉取模型 |
| `ollama run <model>` | 运行模型 |
| `ollama rm <model>` | 删除模型 |
| `ollama show <model>` | 显示模型信息 |
| `ollama cp <src> <dst>` | 复制模型 |
| `ollama create <name> -f <file>` | 创建自定义模型 |

### 更新日志

- **v1.0** - 初始版本，基础安装和使用指南
