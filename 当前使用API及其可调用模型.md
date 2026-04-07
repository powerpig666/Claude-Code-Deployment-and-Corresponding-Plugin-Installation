# API 配置与可调用模型指南

## 目录
- [一、概述](#一概述)
- [二、火山引擎 API](#二火山引擎-api)
- [三、阿里云百炼 API](#三阿里云百炼-api)
- [四、可调用模型详解](#四可调用模型详解)
- [五、API 使用指南](#五api-使用指南)
- [六、常见问题](#六常见问题)
- [七、参考资源](#七参考资源)

---

## 一、概述

本文档汇总了当前可用的 API 服务和可调用的大语言模型，方便开发者快速了解和使用。

### 1.1 API 服务概览

| 服务提供商 | API 类型 | 主要特点 |
|-----------|---------|---------|
| 火山引擎 | 自研/代理 API | 国内访问稳定 |
| 阿里云百炼 | 模型服务平台 | 多种模型可选 |

### 1.2 模型总览

当前可用的模型包括：
- 豆包系列（doubao）
- MiniMax 系列
- GLM 系列
- DeepSeek 系列
- Kimi 系列

---

## 二、火山引擎 API

### 2.1 基本信息

- **服务名称**: 火山引擎
- **官方文档**: https://www.volcengine.com/docs/82379/1928262?lang=zh
- **控制台**: https://www.volcengine.com/

### 2.2 API 配置

#### API Key

当前使用的 API Key：
```
7be0924f-4a53-4567-8e5b-9d71e00160a3
```

**注意**：请妥善保管 API Key，不要泄露到公开场合。

#### 接入点（Endpoint）

参考火山引擎官方文档获取最新的 API 接入地址。

### 2.3 快速开始

#### 步骤 1：获取 API Key

1. 登录火山引擎控制台
2. 进入 API 管理页面
3. 创建或获取 API Key

#### 步骤 2：配置环境

根据使用的 SDK 或工具配置 API Key。

#### 步骤 3：调用 API

使用相应的 SDK 或 HTTP 请求调用 API。

---

## 三、阿里云百炼 API

### 3.1 基本信息

- **服务名称**: 阿里云百炼
- **控制台**: https://bailian.console.aliyun.com/cn-beijing/?spm=5176.29597918.J_SEsSjsNv72yRuRFS2VknO.2.3e73133c0K1pa2&tab=api#/api/?type=model&url=2712195
- **主要特点**: 阿里云旗下的模型服务平台，集成多种大模型

### 3.2 服务特点

- **多模型支持**: 集成多家厂商的大模型
- **统一接口**: 使用统一的 API 调用方式
- **阿里云生态**: 与阿里云其他服务深度集成
- **稳定可靠**: 企业级服务保障

### 3.3 接入方式

1. 登录阿里云百炼控制台
2. 创建应用并获取 API Key
3. 按照文档进行集成开发

---

## 四、可调用模型详解

### 4.1 豆包（doubao）系列

豆包是字节跳动推出的大语言模型系列。

#### doubao-seed-2.0-code

**特点**:
- 专注于代码生成和理解
- 支持多种编程语言
- 代码质量高，可读性好

**适用场景**:
- 代码生成
- 代码补全
- 代码解释
- 代码审查

**推荐配置**:
- 内存: 8GB+
- 网络: 稳定连接

#### doubao-seed-2.0-pro

**特点**:
- 强大的通用能力
- 理解能力强
- 输出质量高

**适用场景**:
- 复杂问题解答
- 内容创作
- 专业领域咨询
- 逻辑推理

#### doubao-seed-2.0-lite

**特点**:
- 轻量级，响应速度快
- 成本较低
- 适合简单任务

**适用场景**:
- 快速问答
- 简单任务处理
- 高并发场景

#### doubao-seed-code

**特点**:
- 代码专用模型
- 编程能力强
- 支持多种语言

**适用场景**:
- 软件开发
- 代码调试
- 技术文档编写

### 4.2 MiniMax 系列

#### minimax-m2.5

**特点**:
- MiniMax 最新模型
- 平衡性能和效率
- 多模态能力（如支持）

**适用场景**:
- 通用对话
- 内容创作
- 信息提取
- 知识问答

### 4.3 GLM 系列

#### glm-4.7

**特点**:
- 智谱 AI 推出的最新模型
- 强大的中文理解能力
- 长文本处理能力强

**适用场景**:
- 中文内容处理
- 长文档分析
- 复杂推理
- 专业知识问答

### 4.4 DeepSeek 系列

#### deepseek-v3.2

**特点**:
- DeepSeek 最新版本
- 代码能力突出
- 数学推理强

**适用场景**:
- 编程辅助
- 数学计算
- 逻辑推理
- 技术问题解答

### 4.5 Kimi 系列

#### kimi-k2.5

**特点**:
- 月之暗面推出的模型
- 长上下文支持
- 文档处理能力强

**适用场景**:
- 长文档阅读
- 文档摘要
- 多文档分析
- 研究资料整理

### 4.6 模型对比选择指南

| 任务类型 | 推荐模型 | 理由 |
|---------|---------|------|
| 代码开发 | doubao-seed-2.0-code / deepseek-v3.2 | 代码能力强 |
| 中文问答 | glm-4.7 | 中文理解好 |
| 快速响应 | doubao-seed-2.0-lite | 轻量快速 |
| 通用任务 | doubao-seed-2.0-pro / minimax-m2.5 | 能力均衡 |
| 长文档处理 | kimi-k2.5 | 长上下文支持 |
| 数学推理 | deepseek-v3.2 | 数学能力强 |

---

## 五、API 使用指南

### 5.1 认证方式

大多数 API 使用 Bearer Token 认证方式：

```http
Authorization: Bearer YOUR_API_KEY
```

### 5.2 请求格式

#### 通用请求结构

```json
{
  "model": "模型名称",
  "messages": [
    {
      "role": "system",
      "content": "系统提示词"
    },
    {
      "role": "user",
      "content": "用户输入"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 2000
}
```

### 5.3 参数说明

| 参数 | 类型 | 说明 | 默认值 |
|-----|------|------|-------|
| model | string | 模型名称 | 必填 |
| messages | array | 消息列表 | 必填 |
| temperature | float | 温度参数，控制随机性 | 0.7 |
| max_tokens | integer | 最大生成 token 数 | 视模型而定 |
| top_p | float | 核采样参数 | 1.0 |
| stream | boolean | 是否流式输出 | false |

### 5.4 代码示例

#### Python 示例

```python
import requests
import json

API_KEY = "your-api-key-here"
API_URL = "your-api-endpoint-here"

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json"
}

data = {
    "model": "doubao-seed-2.0-pro",
    "messages": [
        {
            "role": "user",
            "content": "你好，请介绍一下你自己"
        }
    ],
    "temperature": 0.7
}

response = requests.post(API_URL, headers=headers, json=data)
result = response.json()

print(result["choices"][0]["message"]["content"])
```

#### JavaScript 示例

```javascript
const API_KEY = "your-api-key-here";
const API_URL = "your-api-endpoint-here";

async function callAPI() {
    const response = await fetch(API_URL, {
        method: "POST",
        headers: {
            "Authorization": `Bearer ${API_KEY}`,
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            model: "doubao-seed-2.0-pro",
            messages: [
                {
                    role: "user",
                    content: "你好，请介绍一下你自己"
                }
            ],
            temperature: 0.7
        })
    });

    const result = await response.json();
    console.log(result.choices[0].message.content);
}

callAPI();
```

#### curl 示例

```bash
curl -X POST "your-api-endpoint-here" \
  -H "Authorization: Bearer your-api-key-here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "doubao-seed-2.0-pro",
    "messages": [
      {
        "role": "user",
        "content": "你好，请介绍一下你自己"
      }
    ],
    "temperature": 0.7
  }'
```

### 5.5 最佳实践

#### 1. 错误处理

```python
try:
    response = requests.post(API_URL, headers=headers, json=data)
    response.raise_for_status()
    result = response.json()
except requests.exceptions.HTTPError as e:
    print(f"HTTP 错误: {e}")
except requests.exceptions.ConnectionError:
    print("网络连接错误")
except Exception as e:
    print(f"未知错误: {e}")
```

#### 2. 重试机制

对于临时性错误，建议实现重试机制：

```python
import time
from functools import wraps

def retry(max_retries=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for i in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if i == max_retries - 1:
                        raise
                    print(f"重试 {i+1}/{max_retries}...")
                    time.sleep(delay)
        return wrapper
    return decorator
```

#### 3. 成本控制

- 选择合适的模型（Lite 版本成本更低）
- 合理设置 max_tokens
- 使用流式输出处理长响应
- 缓存常用请求结果

---

## 六、常见问题

### 6.1 API 相关

**Q: API Key 泄露了怎么办？**

A: 立即采取以下措施：
1. 在控制台撤销泄露的 API Key
2. 生成新的 API Key
3. 更新所有使用旧 Key 的配置
4. 检查是否有异常调用记录

**Q: API 调用失败怎么办？**

A: 排查步骤：
1. 检查 API Key 是否正确
2. 确认网络连接正常
3. 查看错误信息，参考官方文档
4. 检查账户余额或配额是否充足

**Q: 如何提高 API 响应速度？**

A: 优化建议：
1. 选择更近的 API 接入点
2. 使用更快的模型（如 Lite 版本）
3. 减少 max_tokens
4. 优化 prompt 长度

### 6.2 模型相关

**Q: 如何选择合适的模型？**

A: 选择指南：
- 代码任务 → doubao-seed-2.0-code / deepseek-v3.2
- 中文任务 → glm-4.7
- 低成本 → doubao-seed-2.0-lite
- 通用任务 → doubao-seed-2.0-pro / minimax-m2.5
- 长文档 → kimi-k2.5

**Q: 模型输出质量不好怎么办？**

A: 优化建议：
1. 调整 temperature 参数
2. 改进 prompt 设计
3. 尝试更强大的模型
4. 使用 Few-shot 示例

**Q: 模型支持哪些语言？**

A: 大多数模型支持：
- 中文
- 英文
- 其他主流语言（视具体模型而定）

### 6.3 技术问题

**Q: 如何处理长文本？**

A: 解决方案：
1. 选择支持长上下文的模型（如 kimi-k2.5）
2. 文本分段处理
3. 使用摘要压缩
4. 检索增强生成（RAG）

**Q: 可以微调模型吗？**

A: 取决于具体平台：
1. 查看平台文档是否支持微调
2. 了解微调成本和周期
3. 准备微调数据集

---

## 七、参考资源

### 7.1 官方文档

- **火山引擎文档**: https://www.volcengine.com/docs/82379/1928262?lang=zh
- **阿里云百炼控制台**: https://bailian.console.aliyun.com/

### 7.2 相关文档

- [Ollama 安装与使用教程](./Ollama安装与使用教程/Ollama安装与使用教程.md)
- [Claude Code 安装与使用指南](./claude code安装与查询资料/claude code安装参考资料.md)
- [Superpowers 安装与使用指南](./superpowers安装与资料查询/superpower安装与使用指南.md)

---

## 附录

### 快速参考卡

#### API 配置速查

| 配置项 | 值 |
|-------|-----|
| 火山引擎 API Key | 7be0924f-4a53-4567-8e5b-9d71e00160a3 |
| 火山引擎文档 | https://www.volcengine.com/docs/82379/1928262 |
| 阿里云百炼 | https://bailian.console.aliyun.com/ |

#### 模型列表速查

| 模型名称 | 厂商 | 特点 |
|---------|------|------|
| doubao-seed-2.0-code | 字节跳动 | 代码专用 |
| doubao-seed-2.0-pro | 字节跳动 | 通用强大 |
| doubao-seed-2.0-lite | 字节跳动 | 轻量快速 |
| doubao-seed-code | 字节跳动 | 代码专用 |
| minimax-m2.5 | MiniMax | 均衡性能 |
| glm-4.7 | 智谱 AI | 中文优势 |
| deepseek-v3.2 | DeepSeek | 代码/数学 |
| kimi-k2.5 | 月之暗面 | 长上下文 |

### 更新日志

- **v1.0** - 初始版本，完整的 API 和模型文档
