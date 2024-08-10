# 兼容OpenAI的百炼服务配置指南

## BASE_URL

BASE_URL是模型服务的网络访问点或地址，用于访问服务提供的功能或数据。

### OpenAI SDK或兼容SDK调用

使用以下BASE_URL：

```
https://dashscope.aliyuncs.com/compatible-mode/v1
```

### HTTP请求调用

使用以下完整访问endpoint：

```
POST https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions
```

## 获取API-KEY

需要开通百炼模型服务并获得API-KEY。详情请参考：获取API-KEY。

## 支持的模型列表

当前OpenAI兼容接口支持以下通义千问系列模型：

### 通义千问

- qwen-long
- qwen-turbo
- qwen-plus
- qwen-max
- qwen-max-0428
- qwen-max-0403
- qwen-max-0107
- qwen-max-longcontext

### 通义千问VL系列

- qwen-vl-plus
- qwen-vl-max

### 通义千问开源系列

- qwen2-57b-a14b-instruct
- qwen2-72b-instruct
- qwen2-7b-instruct
- qwen2-1.5b-instruct
- qwen2-0.5b-instruct
- qwen1.5-110b-chat
- qwen1.5-72b-chat
- qwen1.5-32b-chat
- qwen1.5-14b-chat
- qwen1.5-7b-chat
- qwen1.5-1.8b-chat
- qwen1.5-0.5b-chat
- codeqwen1.5-7b-chat
- qwen-72b-chat
- qwen-14b-chat
- qwen-7b-chat
- qwen-1.8b-longcontext-chat
- qwen-1.8b-chat

这个Markdown格式的文档提供了清晰的结构，方便用户快速了解如何配置和使用兼容OpenAI的百炼服务，包括BASE_URL的设置、API-KEY的获取，以及支持的模型列表。

# 百炼服务HTTP接口调用指南

## 概述

百炼服务提供了与OpenAI结构相似的HTTP接口，方便开发者调用和集成。

## 前提条件

- 开通百炼模型服务
- 获取API-KEY
- 建议将API-KEY配置为环境变量（`$DASHSCOPE_API_KEY`）

## 接口调用

### 基本信息

- 请求方法：POST
- 接口地址：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`

### 请求示例

#### 非流式输出

```bash
curl --location 'https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "qwen-plus",
    "messages": [
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user", 
            "content": "你是谁？"
        }
    ]
}'
```

#### 流式输出

在请求体中添加 `"stream": true`：

```bash
curl --location 'https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "qwen-plus",
    "messages": [
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user", 
            "content": "你是谁？"
        }
    ],
    "stream": true
}'
```

## 响应格式

### 非流式输出

返回完整的JSON响应：

```json
{
    "choices": [
        {
            "message": {
                "role": "assistant",
                "content": "我是来自阿里云的大规模语言模型，我叫通义千问。"
            },
            "finish_reason": "stop",
            "index": 0,
            "logprobs": null
        }
    ],
    "object": "chat.completion",
    "usage": {
        "prompt_tokens": 11,
        "completion_tokens": 16,
        "total_tokens": 27
    },
    "created": 1715252778,
    "system_fingerprint": "",
    "model": "qwen-plus",
    "id": "chatcmpl-xxx"
}
```

### 流式输出

以数据流的形式返回分段的响应。

## 错误处理

异常响应示例：

```json
{
    "error": {
        "message": "Incorrect API key provided. ",
        "type": "invalid_request_error",
        "param": null,
        "code": "invalid_api_key"
    }
}
```

### 常见错误码

| 状态码 | 说明 |
|--------|------|
| 400    | 输入请求错误 |
| 401    | API key不正确 |
| 429    | QPS、QPM超限或额度超限/欠费 |
| 500    | 服务端错误 |
| 503    | 服务端负载过高，可重试 |

## 注意事项

- 使用环境变量存储API密钥可提高安全性
- 流式输出适合需要实时显示结果的场景
- 接口设计与OpenAI API相似，便于快速迁移或集成