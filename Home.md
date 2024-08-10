# Alibaba AI Subsystem Usage Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Setup](#setup)
3. [Configuration](#configuration)
4. [Sending a Request](#sending-a-request)
5. [Handling Responses](#handling-responses)
6. [Best Practices](#best-practices)
7. [Using the Subsystem in Blueprints](#using-the-subsystem-in-blueprints)
8. [Conclusion](#conclusion)

## Introduction

The Alibaba AI Subsystem is a powerful tool for integrating Alibaba's AI capabilities into your Unreal Engine project. This guide will walk you through the setup and usage of the subsystem, covering both C++ and Blueprint implementations.

[OpenAI Chat接口兼容](https://help.aliyun.com/zh/dashscope/developer-reference/compatibility-of-openai-with-dashscope?spm=a2c4g.11186623.0.0.2c423116G6hlsY#341800c1f8h93)

![](https://github.com/zxwzxw/DashScope/blob/2dc633040e430b70d7ed8c4bf13376433017b3ef/DashScope.png)
## Setup

1. Include the necessary header in your project:
   ```cpp
   #include "AlibabaSubsystem.h"
   ```

2. The subsystem is automatically initialized as a Game Instance Subsystem. You can access it in your game code using:
   ```cpp
   UAlibabaSubsystem* AlibabaSubsystem = GetGameInstance()->GetSubsystem<UAlibabaSubsystem>();
   ```

## Configuration

Before using the subsystem, you may want to configure some settings:

```cpp
// Set the API endpoint (optional, has a default value)
AlibabaSubsystem->SetAPIEndpoint(TEXT("https://your-custom-endpoint.com"));

// Set the model name (optional, has a default value)
AlibabaSubsystem->SetModelName(TEXT("your-preferred-model"));

// Set the request timeout in seconds (optional)
AlibabaSubsystem->SetRequestTimeout(60.0f);

// Set the maximum number of requests per minute (optional)
AlibabaSubsystem->SetMaxRequestsPerMinute(100);
```

## Sending a Request

To send a request to the Alibaba AI:

```cpp
FString APIKey = TEXT("your-api-key-here");
FString UserMessage = TEXT("What's the weather like today?");
bool bUseStreamOutput = true; // Set to false for non-streaming response

AlibabaSubsystem->SendRequest(APIKey, UserMessage, bUseStreamOutput);
```

## Handling Responses

### For Streaming Responses

Bind to the `OnStreamResponse` delegate to receive streaming responses:

```cpp
AlibabaSubsystem->OnStreamResponse.AddDynamic(this, &YourClass::HandleStreamResponse);

void YourClass::HandleStreamResponse(const FString& Response, int32 SequenceNumber, bool IsComplete)
{
    // Process the streaming response
    UE_LOG(LogTemp, Log, TEXT("Received stream response: %s"), *Response);
    
    if (IsComplete)
    {
        UE_LOG(LogTemp, Log, TEXT("Stream response complete"));
    }
}
```

### For Non-Streaming Responses

Bind to the `OnRequestComplete` delegate to receive the full response:

```cpp
AlibabaSubsystem->OnRequestComplete.AddDynamic(this, &YourClass::HandleRequestComplete);

void YourClass::HandleRequestComplete(const FString& FullResponse)
{
    // Process the complete response
    UE_LOG(LogTemp, Log, TEXT("Received full response: %s"), *FullResponse);
}
```

### Error Handling

Bind to the `OnRequestError` delegate to handle any errors:

```cpp
AlibabaSubsystem->OnRequestError.AddDynamic(this, &YourClass::HandleRequestError);

void YourClass::HandleRequestError(const FString& ErrorMessage)
{
    // Handle the error
    UE_LOG(LogTemp, Error, TEXT("Request error: %s"), *ErrorMessage);
}
```

## Best Practices

1. Always check if the subsystem is valid before using it.
2. Handle both successful responses and errors in your code.
3. Be mindful of the rate limits when sending requests.
4. Use streaming responses for real-time interactions and non-streaming for shorter, complete responses.

## Using the Subsystem in Blueprints

The Alibaba AI Subsystem can also be easily used in Blueprints. Here's how to set it up and use it:
![](https://github.com/zxwzxw/DashScope/blob/2dc633040e430b70d7ed8c4bf13376433017b3ef/ll1.png)
### Accessing the Subsystem

1. In your Blueprint, use the "Get Game Instance" node.
2. From the Game Instance, use the "Get Subsystem" node.
3. In the Class dropdown of the "Get Subsystem" node, search for and select "AlibabaSubsystem".

### Configuring the Subsystem

You can configure the subsystem using the following function calls:

- Set API Endpoint
- Set Model Name
- Set Request Timeout
- Set Max Requests Per Minute

Simply drag off the Alibaba Subsystem reference and search for these functions.

### Sending a Request

To send a request:

1. Drag off the Alibaba Subsystem reference.
2. Search for and select the "Send Request" function.
3. Connect your API Key, User Message, and Use Stream Output (boolean) to the appropriate pins.

### Handling Responses

To handle responses, you need to bind to the appropriate event dispatchers:

1. Drag off the Alibaba Subsystem reference.
2. In the context menu, go to "Add Event Dispatcher for..."
3. Choose the appropriate event:
   - "On Stream Response" for streaming responses
   - "On Request Complete" for non-streaming responses
   - "On Request Error" for error handling

4. Create custom event nodes from these bindings and implement your response handling logic.

Here's what each event provides:

- On Stream Response: 
  - Response (String)
  - Sequence Number (Integer)
  - Is Complete (Boolean)

- On Request Complete:
  - Full Response (String)

- On Request Error:
  - Error Message (String)

### Example Blueprint Setup

Here's a simple example of how your Blueprint might look:

1. In the BeginPlay event:
   - Get the Alibaba Subsystem
   - Set up configuration (if needed)
   - Bind to events

2. Create a custom function to send a request:
   - Get the Alibaba Subsystem
   - Call Send Request with your parameters

3. Create custom events for handling responses:
   - One for stream response
   - One for request complete
   - One for request error

4. In these custom events, implement your logic for handling the AI responses or errors.

### Best Practices for Blueprints

1. Store the Alibaba Subsystem reference as a variable for easy access throughout your Blueprint.
2. Use a separate function for sending requests to keep your Blueprint organized.
3. Consider using a Switch node on the "Is Complete" boolean in the stream response to handle partial and complete responses differently.
4. Use the sequence number in streaming responses to ensure proper ordering of responses if needed.

流式输出（Stream Output）
![](https://github.com/zxwzxw/DashScope/blob/2dc633040e430b70d7ed8c4bf13376433017b3ef/ll2.png)

非流式输出（non-streaming output）
![](https://github.com/zxwzxw/DashScope/blob/2dc633040e430b70d7ed8c4bf13376433017b3ef/ll3.png)

## Conclusion

Whether you prefer C++ or Blueprints, the Alibaba AI Subsystem provides a flexible and powerful way to integrate AI capabilities into your Unreal Engine project. By following this guide, you should be able to set up, configure, and use the subsystem effectively in your game or application.