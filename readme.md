# Setup

- Select the environment named `env`.
    
- In Authorization, choose Bearer Token and paste your `OLLM api_key` into the token field.
    

---

# Supported models
This list may be outdated. For the most up-to-date version, visit:
https://console.ollm.com/dashboard/model-list
### NEAR

| Provider | Model ID | Context | Price Input (/1M) | Price Output (/1M) |
| --- | --- | --- | --- | --- |
| deepseek | near/DeepSeek-V3.1 | 128K | $1.00 /M | $2.50 /M |
| zai | near/GLM-4.6 | 200K | $1.20 /M | $3.60 /M |
| openai | near/gpt-oss-120b | 131K | $0.20 /M | $0.60 /M |
| alibaba | near/Qwen3-30B-A3B-Instruct-2507 | 262K | $0.15 /M | $0.45 /M |

---

### Phala

| Provider | Model ID | Context | Price Input (/1M) | Price Output (/1M) |
| --- | --- | --- | --- | --- |
| deepseek | phala/deepseek-chat-v3-0324 | 163K | $0.28 /M | $1.14 /M |
| deepseek | phala/deepseek-chat-v3.1 | 164K | $1.00 /M | $2.50 /M |
| deepseek | phala/deepseek-r1-0528 | 164K | $2.00 /M | $2.00 /M |
| google | phala/gemma-3-27b-it | 53K | $0.11 /M | $0.40 /M |
| zai | phala/glm-4.6 | 203K | $0.75 /M | $2.00 /M |
| openai | phala/gpt-oss-120b | 131K | $0.10 /M | $0.49 /M |
| openai | phala/gpt-oss-20b | 131K | $0.04 /M | $0.15 /M |
| meta | phala/llama-3.3-70b-instruct | 131K | $2.00 /M | $2.00 /M |
| alibaba | phala/qwen-2.5-7b-instruct | 32K | $0.04 /M | $0.10 /M |
| alibaba | phala/qwen2.5-vl-72b-instruct | 128K | $0.59 /M | $0.59 /M |
| alibaba | phala/qwen3-30b-a3b-instruct-2507 | 262K | $0.15 /M | $0.45 /M |
| alibaba | phala/qwen3-coder-480b-a35b-instruct | 262K | $2.00 /M | $2.00 /M |
| alibaba | phala/qwen3-vl-30b-a3b-instruct | 262K | $2.00 /M | $2.00 /M |

---

# Troubleshooting

### Cloud Agent Error (30-Second Timeout)

If you encounter the following error:

<img src="https://content.pstmn.io/d1c0c1a2-eebc-439b-9a2a-b143fc9adf87/aW1hZ2UucG5n" alt="Web%20Client/%20Agent" width="1172" height="49">

This happens because the request is being executed using the **Postman Cloud Agent**.  
The Cloud Agent has a **strict 30-second timeout**, which causes long-running requests (such as LLM API calls) to fail automatically.

---

### ❓ Why does this happen?

The Cloud Agent is used when:

- you run Postman in the **Web client**, or
    
- no local agent (Browser Agent / Desktop Agent) is available.
    

The Cloud Agent cannot handle:

- long-running responses
    
- large responses
    
- streaming data
    
- LLM requests that take more than 30 seconds
    

As a result, the request is terminated after exactly 30 seconds.

---

## ✅ Recommended Solution: Use the Postman Desktop App

To remove all request time limits, it is recommended to use the **Postman Desktop App** instead of the Web client.

The Desktop App uses the **local Desktop Agent**, which provides:

- no 30-second timeout
    
- support for long-running or streaming responses
    
- higher performance and stability
    

**Download Postman Desktop App:**  
[https://www.postman.com/downloads/](https://www.postman.com/downloads/)

---

## Summary

| Issue | Cause | Solution |
| --- | --- | --- |
| _Cloud Agent Error (Timeout after 30s)_ | Web client uses Cloud Agent | Install and use the Desktop App |
