# Supported Models

The SDK ships model ID constants in two static classes in the `GenerativeAI` namespace:

- `GoogleAIModels`: Gemini API (Google AI Studio) model IDs, most with the `models/` prefix.
- `VertexAIModels`: Vertex AI model IDs, without a prefix.

You can always pass any model ID string yourself. The constants are a convenience and follow Google's
[models](https://ai.google.dev/gemini-api/docs/models) and [deprecations](https://ai.google.dev/gemini-api/docs/deprecations)
pages as of the v4.3.0 release.

```csharp
var model = new GenerativeModel(apiKey, GoogleAIModels.Gemini38Flash);
```

`GoogleAIModels.DefaultGeminiModel` is `Gemini38Flash` (`models/gemini-3.8-flash`). It was `gemini-2.5-flash` in v3.x.
The SDK uses it when you don't pass a model and the `GOOGLE_AI_MODEL` environment variable is not set.

> **Vertex AI and the `global` location:** Google serves the newest Gemini models on Vertex AI from the `global`
> location. With `region: "global"`, the SDK uses the `https://aiplatform.googleapis.com` endpoint instead of
> `https://{region}-aiplatform.googleapis.com`. If a new model returns "not found" in a regional location, try `global`:
>
> ```csharp
> var vertex = new VertexAI(projectId: "my-project", region: "global");
> var model = vertex.CreateGenerativeModel(VertexAIModels.Gemini.Gemini38Flash);
> ```

---

## Gemini API (`GoogleAIModels`)

### Text and multimodal

| Constant | Model ID | Notes |
|---|---|---|
| `Gemini4Neon` | `models/gemini-4-neon` | Gemini 4 |
| `Gemini4Helium` | `models/gemini-4-helium` | Gemini 4 |
| `GeminiHelium` | `models/gemini-helium` | |
| `Gemini4Hydrogen` | `models/gemini-4-hydrogen` | Gemini 4, GA |
| `Gemini4Carbon` | `models/gemini-4-carbon` | Gemini 4, GA |
| `Gemini4Argon` | `models/gemini-4-argon` | Gemini 4, GA |
| `Gemini38Flash` | `models/gemini-3.8-flash` | Stable; **default model** |
| `Gemini37Flash` | `models/gemini-3.7-flash` | Stable |
| `Gemini36Flash` | `models/gemini-3.6-flash` | Stable |
| `Gemini35Flash` | `models/gemini-3.5-flash` | Stable |
| `Gemini35FlashLite` | `models/gemini-3.5-flash-lite` | Stable |
| `Gemini31FlashLite` | `models/gemini-3.1-flash-lite` | Stable; shutdown scheduled May 7, 2027 |
| `Gemini31ProPreview` | `models/gemini-3.1-pro-preview` | Preview |
| `Gemini31ProPreviewCustomTools` | `models/gemini-3.1-pro-preview-customtools` | Preview, tuned for custom tools |
| `Gemini3FlashPreview` | `gemini-3-flash-preview` | Preview; Google recommends `Gemini36Flash` instead |
| `Gemini25FlashLite` | `models/gemini-2.5-flash-lite` | Stable |
| `GeminiFlashLatest` | `models/gemini-flash-latest` | Alias that Google moves to the latest Flash release |
| `GeminiFlashLiteLatest` | `models/gemini-flash-lite-latest` | Alias that Google moves to the latest Flash-Lite release |
| `GeminiProLatest` | `models/gemini-pro-latest` | Alias that Google moves to the latest Pro release |

> Google deprecated `temperature`, `topP` and `topK` for Gemini 3.6 and later models. The SDK never sets them on its own.
> The `GenerationConfig` properties are still there for older models and Vertex AI.

### Gemma

| Constant | Model ID |
|---|---|
| `Gemma4_26B_A4B` | `models/gemma-4-26b-a4b-it` |
| `Gemma4_31B` | `models/gemma-4-31b-it` |

### Live API, speech and TTS

| Constant | Model ID | Notes |
|---|---|---|
| `GeminiLive1` | `models/gemini-live-1` | Works with [Live Interactions](Interactions-API#live-interactions-experimental) |
| `GeminiLiveDuplex1` | `models/gemini-live-duplex-1` | Doesn't accept text input in Live Interactions |
| `Gemini4Live` | `models/gemini-4-live` | Live API, supports thinking |
| `Gemini4LiveTranslate` | `models/gemini-4-live-translate` | Real-time speech translation through the Live API |
| `Genie4` | `models/genie-4` | Real-time audio and video generation through the Live API |
| `Gemini38Live` | `models/gemini-3.8-live` | Live API, GA |
| `Gemini38LiveExtendedThinking` | `models/gemini-3.8-live-extended-thinking` | Live API with extended thinking, GA |
| `Gemini35LiveTranslatePreview` | `models/gemini-3.5-live-translate-preview` | Real-time speech translation |
| `Gemini31FlashLivePreview` | `models/gemini-3.1-flash-live-preview` | Preview |
| `Gemini25FlashNativeAudioPreview122025` | `models/gemini-2.5-flash-native-audio-preview-12-2025` | Shutdown scheduled March 31, 2027 |
| `GeminiTranscribe1` | `models/gemini-transcribe-1` | Speech-to-text for pre-recorded audio |
| `GeminiTranscribeLive1` | `models/gemini-transcribe-live-1` | Streaming speech-to-text |
| `Gemini35Transcribe` | `models/gemini-3.5-transcribe` | Speech-to-text |
| `Gemini35TranscribeLive` | `models/gemini-3.5-transcribe-live` | Streaming speech-to-text |
| `Gemini38FlashTts` | `models/gemini-3.8-flash-tts` | Text-to-speech, GA |
| `Gemini38FlashLiteTts` | `models/gemini-3.8-flash-lite-tts` | Text-to-speech, GA |
| `Gemini31FlashTtsPreview` | `models/gemini-3.1-flash-tts-preview` | Shutdown scheduled December 18, 2026 |

See [Multimodal Live API](Multimodal-Live-API).

### Image generation

| Constant | Model ID | Notes |
|---|---|---|
| `GeminiNanoBanana3` | `models/gemini-nano-banana-3` | Image generation and editing |
| `GeminiNanoBanana21` | `models/gemini-nano-banana-2.1` | GA; default for `GenerativeAIImageGenerator` |
| `Gemini31FlashImage` | `models/gemini-3.1-flash-image` | GA |
| `Gemini31FlashLiteImage` | `models/gemini-3.1-flash-lite-image` | GA |
| `Gemini3ProImage` | `models/gemini-3-pro-image` | GA |
| `Gemini25FlashImage` | `models/gemini-2.5-flash-image` | Shutdown scheduled March 15, 2027 |

All Imagen models are retired, on the Gemini API and (since June 30, 2026) on Vertex AI, so use the Gemini image
models above. See [Image Generation](Image-Generation).

### Video generation (`GoogleAIModels.Video`)

| Constant | Model ID | Notes |
|---|---|---|
| `Video.GeminiOmni12Flash` | `models/gemini-omni-1.2-flash` | GA |
| `Video.GeminiOmni11Flash` | `models/gemini-omni-1.1-flash` | Routed to Omni 1.2 Flash from December 3, 2026 |

Veo is retired on the Gemini API. `VideoGenerationModel` now throws `NotSupportedException` on the Gemini API.
To generate video there, use Gemini Omni through the [Interactions API](Interactions-API), or use Veo on Vertex AI.
See [Video Generation](Video-Generation).

### Music (`GoogleAIModels.Music`)

| Constant | Model ID | Notes |
|---|---|---|
| `Music.Lyria4` | `models/lyria-4` | Full-length songs |
| `Music.Lyria35` | `models/lyria-3.5` | Stable |
| `Music.Lyria3ProPreview` | `models/lyria-3-pro-preview` | Preview |
| `Music.Lyria3ClipPreview` | `models/lyria-3-clip-preview` | Short clips |

### Embeddings

| Constant | Model ID | Notes |
|---|---|---|
| `GeminiEmbedding2` | `models/gemini-embedding-2` | Stable |
| `GeminiEmbedding` | `models/gemini-embedding-001` | Stable; shutdown scheduled May 14, 2028. Default for the MEAI embedding generator |
| `TextEmbedding005` | `text-embedding-005` | Vertex AI text embedding model |

`EmbeddingModel` checks the model against `SupportedEmbedingModels.All`. In v4 the check compares bare model IDs, so
`models/gemini-embedding-001`, `publishers/google/models/gemini-embedding-001` and `gemini-embedding-001` all pass.
See [Embeddings](Embeddings).

### Agents, robotics and specialized models

| Constant | Model ID | Notes |
|---|---|---|
| `Agents.DeepResearchPreview042026` | `deep-research-preview-04-2026` | Deep Research agent (Interactions API) |
| `Agents.DeepResearchMaxPreview042026` | `deep-research-max-preview-04-2026` | Deep Research Max agent |
| `Agents.AntigravityPreview092026` | `antigravity-preview-09-2026` | Antigravity agent |
| `GeminiDecision2` | `models/gemini-decision-2` | Used by the Decisions API |
| `GeminiDecision1` | `models/gemini-decision-1` | Used by the Decisions API |
| `GeminiRoboticsEr2Preview` | `models/gemini-robotics-er-2-preview` | Robotics-ER 2 |
| `GeminiRoboticsEr2StreamingPreview` | `models/gemini-robotics-er-2-streaming-preview` | Robotics-ER 2, streaming |

See [Interactions API](Interactions-API) and [Agent APIs](Agent-APIs).

---

## Vertex AI (`VertexAIModels`)

### `VertexAIModels.Gemini`

| Constant | Model ID |
|---|---|
| `Gemini4Hydrogen` | `gemini-4-hydrogen` |
| `Gemini4Carbon` | `gemini-4-carbon` |
| `Gemini4Argon` | `gemini-4-argon` |
| `Gemini4CarbonCyberPermissive` | `gemini-4-carbon-cyber-permissive` (allowlist) |
| `Gemini4ArgonCyberPermissive` | `gemini-4-argon-cyber-permissive` (allowlist) |
| `Gemini38Flash` | `gemini-3.8-flash` |
| `Gemini38FlashCyber` | `gemini-3.8-flash-cyber` |
| `Gemini37Flash` | `gemini-3.7-flash` (retires Jan 28, 2027) |
| `Gemini36Flash` | `gemini-3.6-flash` (retires Nov 19, 2026) |
| `Gemini35Flash` | `gemini-3.5-flash` |
| `Gemini35FlashLite` | `gemini-3.5-flash-lite` |
| `Gemini31FlashLite` | `gemini-3.1-flash-lite` |
| `Gemini31ProPreview` | `gemini-3.1-pro-preview` |
| `Gemini3FlashPreview` | `gemini-3-flash-preview` |
| `Gemini38Live` | `gemini-3.8-live` |
| `Gemini38FlashTts` | `gemini-3.8-flash-tts` |
| `Gemini38FlashLiteTts` | `gemini-3.8-flash-lite-tts` |
| `GeminiNanoBanana21` | `gemini-nano-banana-2.1` |
| `Gemini3ProImage` | `gemini-3-pro-image` |
| `Gemini31FlashImage` | `gemini-3.1-flash-image` |
| `Gemini31FlashLiteImage` | `gemini-3.1-flash-lite-image` |
| `Gemini25FlashImage` | `gemini-2.5-flash-image` (retires Mar 15, 2027) |
| `Gemini25Pro` | `gemini-2.5-pro` |
| `Gemini25Flash` | `gemini-2.5-flash` |
| `Gemini25FlashLite` | `gemini-2.5-flash-lite` |
| `TextEmbedding005` | `text-embedding-005` |
| `Gemma3_1B` / `Gemma3_4B` / `Gemma3_12B` / `Gemmma3_27B` | `gemma-3-1b-it` / `gemma-3-4b-it` / `gemma-3-12b-it` / `gemma-3-27b-it` |
| `Gemma3n_E4B` / `Gemma3n_E2B` | `gemma-3n-e4b-it` / `gemma-3n-e2b-it` |

`VertexAIModels.Gemini` also keeps a few preview IDs (`Gemini25FlashPreviewTTS`, `Gemini25ProPreviewTTS`,
`Gemini25FlashImagePreview`, `Gemini3FlashPreview`, `Gemini3ProPreview`, `Gemini3ProImagePreview`). Prefer the GA
IDs above. Retired 2.0 and old 2.5 preview IDs were removed in 4.0.1.

### `VertexAIModels.Embeddings`

| Constant | Model ID |
|---|---|
| `GeminiEmbedding001` | `gemini-embedding-001` |
| `TextMultilingualEmbedding002` | `text-multilingual-embedding-002` |
| `TextEmbedding004` | `text-embedding-004` |
| `MultimodalEmbedding` | `multimodalembedding` |

On Vertex AI, the SDK sends Gemini and model-as-a-service embedding models to `embedContent`/`batchEmbedContents`.
It sends other text embedding models, such as `text-embedding-005`, `text-embedding-004` and `text-multilingual-embedding-002`, to `predict`.

### `VertexAIModels.Video`

| Constant | Model ID |
|---|---|
| `GeminiOmni12Flash` | `gemini-omni-1.2-flash` (video generation and editing) |
| `Veo31Generate001` | `veo-3.1-generate-001` (default for `VideoGenerationModel`) |
| `Veo31FastGenerate001` | `veo-3.1-fast-generate-001` |

### Other

- `VertexAIModels.Gemma`: `GemmaModel` (`gemma`), `CodeGemma` (`codegemma`), `PaliGemma` (`paligemma`)
- `VertexAIModels.MedLM`: `MedLMMedium` (`medlm-medium`), `MedLMLarge` (`medlm-large`)

---

## Deprecated and removed constants

### Deprecated, but still served for now

These constants still work, but they are marked `[Obsolete(..., false)]`, so using one gives compiler warning
CS0618. The replacement is in the warning message.

| Constant | Status | Use instead |
|---|---|---|
| `Gemini25Flash` | Deprecated; from Dec 1, 2026 requests are routed to gemini-3.5-flash-lite | `Gemini38Flash` or `Gemini35FlashLite` |
| `Gemini25Pro` | Deprecated; from Dec 1, 2026 requests are routed to gemini-3.8-flash | `Gemini38Flash` or a Gemini 4 model |
| `Gemini25FlashPreviewTts`, `Gemini25ProPreviewTts` | Shutdown Dec 18, 2026 | `Gemini38FlashTts` |
| `Gemini3ProImagePreview` | Shut down Jun 25, 2026 (still listed by the API) | `Gemini3ProImage` |
| `Gemini25ComputerUsePreview102025` | Shut down Jul 28, 2026 (still listed by the API) | Computer Use is now a GA tool on current Gemini models |
| `Gemini25FlashNativeAudioLatest`, `Gemini25FlashNativeAudioPreview092025` | No longer in Google's docs | `Gemini38Live` |
| `Aqa` | No longer in Google's docs | See [Legacy Semantic Retrieval (AQA)](Legacy-Semantic-Retrieval-(AQA)) |
| `VertexAIModels.Gemini.Gemini36Flash` | Retires on Vertex AI Nov 19, 2026 | `VertexAIModels.Gemini.Gemini38Flash` |
| `VertexAIModels.Gemini.Gemini25Flash`, `Gemini25Pro`, `Gemini25FlashLite` | Listed by Google as retired on Vertex AI since Oct 20, 2026 | `Gemini38Flash`, `Gemini35Flash` or `Gemini35FlashLite` |

### Deprecated and no longer served

| Constant | Status | Use instead |
|---|---|---|
| `Music.LyriaRealtimeExp` | Google ended live music generation; `[Obsolete]` since 4.3.0 | `Music.Lyria4` or `Music.Lyria35` |

### Removed in 4.0.1

Constants for models that Google has shut down were **removed** in version 4.0.1, so code that uses them no longer
compiles. Replace them as follows. If you need one of these IDs anyway, pass the model ID as a string.

**Gemini API (`GoogleAIModels`)**

| Removed constant(s) | Use instead |
|---|---|
| `Gemini2Flash`, `Gemini2FlashLatest`, `Gemini2FlashExp`, `Gemini2FlashThinkingExp0121`, `Gemini25FlashPreview0417`, `Gemini25ProPreview0520`, `Gemini25FlashPreview092025` | `Gemini38Flash` |
| `Gemini2FlashLite`, `Gemini2FlashLitePreview`, `Gemini25FlashLitePreview092025`, `Gemini25FlashLitePreview0617` | `Gemini35FlashLite` |
| `Gemini3ProPreview`, `Gemini25ProExp0325`, `Gemini25ProPreview0325`, `Gemini25ProPreview0506`, `Gemini25ProPreview0605` | `Gemini31ProPreview` or a Gemini 4 model |
| `Gemini2FlashLive001`, `GeminiLive25FlashPreview`, `Gemini25FlashLivePreview`, `Gemini25FlashPreviewNativeAudioDialog` | `Gemini38Live` |
| `Gemini25FlashPreviewNativeAudioThinkingDialog` | `Gemini38LiveExtendedThinking` |
| `Gemini25FlashImagePreview`, `Gemini2FlashExpImageGeneration`, `Gemini2FlashPreviewImageGeneration` | `GeminiNanoBanana21` or `Gemini31FlashImage` |
| `GeminiRoboticsEr15Preview` | `GeminiRoboticsEr2Preview` |
| `TextEmbedding` (`text-embedding-004`), `Embedding` (`embedding-001`), `GeminiEmbeddingExp` | `GeminiEmbedding2` or `GeminiEmbedding` |
| `Gemma3_1B`, `Gemma3_4B`, `Gemma3_12B`, `Gemmma3_27B`, `Gemma3n_E4B`, `Gemma3n_E2B` (Gemma 3 is still on Vertex AI through `VertexAIModels.Gemini`) | `Gemma4_26B_A4B` or `Gemma4_31B` |
| `Experimental.LearnLM2FlashExp` | — |
| The whole `Imagen` class | `GeminiNanoBanana21`, `Gemini3ProImage` or `Gemini31FlashLiteImage` (see [Image Generation](Image-Generation)) |
| `Video.Veo2Generate001`, `Video.Veo3Generate001`, `Video.Veo3FastGenerate001`, `Video.Veo3GeneratePreview`, `Video.Veo3FastGeneratePreview`, `Video.Veo31GeneratePreview`, `Video.Veo31FastGeneratePreview` | `Video.GeminiOmni12Flash` |

**Vertex AI (`VertexAIModels`)**

Based on Google's [retired models table](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-versions).

| Removed constant(s) | Use instead |
|---|---|
| `Gemini.Gemini2Flash`, `Gemini2FlashLatest`, `Gemini2ProExp`, `Gemini25ProExp0325`, `Gemini25ProPreview0325`, `Gemini25ProPreview0506`, `Gemini25FlashPreview0417`, `Gemini25FlashPreview0520` | `Gemini.Gemini38Flash` |
| `Gemini.Gemini2FlashLite` | `Gemini.Gemini35FlashLite` |
| `Gemini.Gemini2FlashLive001` | `Gemini.Gemini38Live` |
| `Embeddings.TextEmbeddingGecko001`, `TextEmbeddingGecko002`, `TextEmbeddingGecko003`, `TextEmbeddingGeckoMultilingual001` | `Embeddings.GeminiEmbedding001` |
| `Codey.CodeGecko` (and the `Codey` class) | `Gemini.Gemini35FlashLite` |
| The whole `Imagen` class (all Imagen and `imagegeneration@` models, retired Jun 30, 2026) | `Gemini.GeminiNanoBanana21`, `Gemini3ProImage`, `Gemini31FlashImage` or `Gemini25FlashImage` |
| `Video.Veo2Generate001`, `Video.Veo3Generate001`, `Video.Veo3FastGenerate001` (retired Jun 30, 2026), `Video.Veo3GeneratePreview`, `Video.Veo3FastGeneratePreview`, `Video.Veo31GeneratePreview`, `Video.Veo31FastGeneratePreview` | `Video.Veo31Generate001` or `Video.Veo31FastGenerate001` |

`VideoGenerationModel` and `VertexAI.CreateVideoGenerationModel()` now default to `Video.Veo31Generate001`.
