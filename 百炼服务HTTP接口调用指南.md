以下是将上述信息整理成Markdown格式的版本：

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