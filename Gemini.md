# Project Gemini Integration Guide

This document provides instructions on how to configure, use, and test the Gemini model integration within this project.

---

## 1. Overview

This project integrates with Google's Gemini models to generate content. It provides a set of classes and functions to simplify interactions with the Gemini API, including making basic and parallel calls, handling streaming responses, and managing model configurations.

The primary classes for this integration are:
-   `GeminiModel`: A straightforward class for making single and parallel calls to a Gemini model.
-   `Gemini (BaseLlm)`: A more advanced class designed for asynchronous operations, streaming, and complex request/response handling.

---

## 2. Configuration

To use the Gemini models, you must first configure the necessary credentials and settings. The project can be configured to use Gemini directly or via an endpoint like OpenRouter.

### Setting up the Gemini Configuration

The `setup_gemini_config` function creates the required configuration dictionary.

**Example:**

```python
def setup_gemini_config(api_key):
    """
    Create a configuration for using Gemini via OpenRouter.

    Args:
        api_key: OpenRouter API key

    Returns:
        Dictionary with configuration settings
    """
    return {
        "model_name": "google/gemini-2.0-flash-001",
        "provider": "openai_endpoint",
        "openai_endpoint_url": "https://openrouter.ai/api/v1",
        "api_key": api_key,
    }

# Usage
# The API key can be passed directly or sourced from environment variables 
# like 'OPENAI_ENDPOINT_API_KEY' or 'LDR_LLM__OPENAI_ENDPOINT_API_KEY'.
gemini_config = setup_gemini_config(api_key="YOUR_API_KEY")
```

---

## 3. Usage

### 3.1. Basic Model Calls (`GeminiModel`)

For simple, synchronous requests, use the `GeminiModel` class. It includes automatic retries for failed attempts.

**Initialization:**

```python
# Initialize the model
gemini = GeminiModel(
    model_name="gemini-2.0-flash-001",
    temperature=0.01
)
```

**Making a Single Call:**

```python
prompt = "Explain the theory of relativity in one sentence."
response = gemini.call(prompt)
print(response)
```

**Making Parallel Calls:**

The `call_parallel` method allows you to send multiple prompts concurrently, which is efficient for batch processing.

```python
prompts = [
    "What is the capital of France?",
    "Summarize the plot of 'The Great Gatsby'.",
    "Write a short poem about the moon."
]

responses = gemini.call_parallel(prompts, timeout=60)

for i, response in enumerate(responses):
    print(f"Prompt {i}: {prompts[i]}")
    print(f"Response {i}: {response}\n")
```

### 3.2. Asynchronous & Streaming Calls (`Gemini`)

For advanced use cases, such as asynchronous operations or streaming responses, use the `Gemini` class that inherits from `BaseLlm`.

**Initialization:**

```python
# This class uses the 'gemini-1.5-flash' model by default
gemini_llm = Gemini()
```

**Generating Content Asynchronously:**

This method is ideal for non-blocking operations.

```python
import asyncio

async def main():
    llm_request = LlmRequest(
        model='gemini-1.5-flash',
        contents=[...] # Define your request contents here
    )
    
    async for response in gemini_llm.generate_content_async(llm_request):
        print(response)

# Run the async function
asyncio.run(main())
```

**Streaming Responses:**

To receive the response in chunks as it's being generated, set `stream=True`.

```python
async def stream_example():
    llm_request = LlmRequest(...)
    
    async for response_chunk in gemini_llm.generate_content_async(llm_request, stream=True):
        # Process each chunk as it arrives
        print(response_chunk.content.parts[0].text, end="")

asyncio.run(stream_example())
```

### 3.3. Working with Schemas

The integration provides utilities to convert between Gemini and JSON schemas, which is useful for defining the expected structure of model outputs.

**Gemini Schema to JSON Schema:**

```python
# Assuming 'gemini_schema' is an instance of the Gemini Schema class
json_schema = gemini_to_json_schema(gemini_schema)
print(json_schema)
```

**OpenAPI (JSON) Schema to Gemini Schema:**

```python
# Assuming 'openapi_schema' is a dictionary representing a valid JSON schema
gemini_schema = _to_gemini_schema(openapi_schema)
```

---

## 4. Testing

To facilitate unit testing without making actual API calls, you can use the provided mock session.

**Mocking a Gemini Session:**

Use `mock_gemini_session` to create a mock object that can be used in place of a real Gemini session in your tests.

```python
from unittest import mock

def test_my_feature_with_gemini():
    mock_session = mock_gemini_session()
    
    # Configure your test to use the mock session
    # ... your test logic here ...
```
