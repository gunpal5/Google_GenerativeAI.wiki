# Google GenerativeAI .NET SDK — Documentation

The unofficial .NET SDK for **Google Gemini** (Gemini API / Google AI Studio) and **Vertex AI**. It is a REST-based,
NativeAOT-compatible client covering content generation, multimodal input, structured output, function calling,
the Live API, the Interactions API, File Search, batch processing, tuning, RAG and more.

> **Version 4.0** brings parity with the latest Google APIs. Upgrading from 3.x? Start with the
> [Migration Guide](Migration-Guide-v4) and the [Release Notes](Release-Notes-v4).

## Packages

| Package | Purpose |
|---|---|
| [`Google_GenerativeAI`](https://www.nuget.org/packages/Google_GenerativeAI) | Core SDK: models, clients and types for the Gemini API and Vertex AI. |
| [`Google_GenerativeAI.Tools`](https://www.nuget.org/packages/Google_GenerativeAI.Tools) | Function calling helpers, source-generated tools and MCP integration. |
| [`Google_GenerativeAI.Auth`](https://www.nuget.org/packages/Google_GenerativeAI.Auth) | OAuth, service account and Application Default Credentials authenticators. |
| [`Google_GenerativeAI.Microsoft`](https://www.nuget.org/packages/Google_GenerativeAI.Microsoft) | `Microsoft.Extensions.AI` implementations (`IChatClient`, embeddings, images). |
| [`Google_GenerativeAI.Web`](https://www.nuget.org/packages/Google_GenerativeAI.Web) | Dependency injection and configuration for ASP.NET Core. |
| [`Google_GenerativeAI.Live`](https://www.nuget.org/packages/Google_GenerativeAI.Live) | Real-time Multimodal Live API and Live Music over WebSockets. |

Supported frameworks: .NET 6, 7, 8, 9, 10 and 11, .NET Standard 2.0 and .NET Framework 4.6.2.

## Start here

1. [Initialization](Initialization) — create a `GoogleAi` or `VertexAI` client and a model.
2. [Authentication](Authentication) — API keys, ADC, service accounts and OAuth.
3. [Generate Content](Generate-Content) — your first request, then [Streaming](Streaming) and [Chat Session](Chat-Session).
4. [Supported Models](Supported-Models) — current model constants and their replacements for retired models.

## Documentation map

| Area | Pages |
|---|---|
| **Core** | [Generate Content](Generate-Content) · [Chat Session](Chat-Session) · [Streaming](Streaming) · [Multimodal Features](Multimodal-Features) · [JSON Mode](Json-Mode) · [Function Calling](Function-Calling) · [Embeddings](Embeddings) · [Context Caching](Context-Caching) |
| **Gemini APIs** | [Interactions API](Interactions-API) · [Multimodal Live API](Multimodal-Live-API) · [File Search](File-Search) · [Batch API](Batch-API) · [Model Tuning](Model-Tuning) · [Webhooks](Webhooks) · [Agent APIs](Agent-APIs) · [Image Generation](Image-Generation) · [Video Generation](Video-Generation) · [Speech Generation](Speech-Generation) · [Files Client](Files-Client) · [Model Client](Model-Client) |
| **Vertex AI** | [Vertex RAG Engine](Vertex-RAG-Engine) |
| **Integrations** | [Microsoft.Extensions.AI](Microsoft.Extensions.AI-IChatClient-Implementation) · [Model Context Protocol](MCP-(Model-Context-Protocol)-Integration) · [ASP.NET Core / Web](Web-Application-Integration) |
| **Guides** | [Configuration & Error Handling](Configuration-and-Error-Handling) · [NativeAOT & Trimming](NativeAOT-and-Trimming-Guidelines) · [Migration Guide (v4)](Migration-Guide-v4) · [Release Notes (v4)](Release-Notes-v4) |
| **Legacy** | [Semantic Retrieval (AQA)](Legacy-Semantic-Retrieval-(AQA)) |

## Samples

Runnable projects live in the repository's [`samples`](https://github.com/gunpal5/Google_GenerativeAI/tree/main/samples)
folder: MCP integration, two-way audio (WPF, Live API), web application integration, Vertex RAG Q&A, semantic
retrieval and a JavaScript code-executor tool.

## Contributing and support

Issues and pull requests are welcome on [GitHub](https://github.com/gunpal5/Google_GenerativeAI). The SDK is released
under the [MIT License](https://github.com/gunpal5/Google_GenerativeAI/blob/main/LICENSE).
