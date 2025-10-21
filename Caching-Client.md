## Overview

The `CachingClient` enables management of cached content for Gemini model integration, supporting creation, retrieval, update, and deletion of cached contexts through the Gemini Caching API. Cached content allows you to store large contexts (documents, conversation history, etc.) and reuse them across multiple requests, significantly reducing token costs and improving response times.

## Key Methods

**Creation Operations:**
- `CreateCachedContentAsync`: Creates a new cached content resource with specified contents, system instructions, and tools

**Retrieval & Management:**
- `GetCachedContentAsync`: Fetches a specific cached content resource by name
- `ListCachedContentsAsync`: Lists all cached contents with pagination support
- `UpdateCachedContentAsync`: Updates cached content properties (e.g., TTL, expiration time)
- `DeleteCachedContentAsync`: Removes cached content resources

## Integration with GenerativeModel

The `GenerativeModel` class includes a `CachedContent` property, allowing you to attach cached context to your model instance for efficient multi-turn conversations:

```csharp
// Create cached content first
var cachingClient = new CachingClient(platform);
var cachedContent = new CachedContent
{
    DisplayName = "Product Documentation",
    Model = "models/gemini-2.5-flash",
    Contents = new List<Content>
    {
        new Content
        {
            Role = "user",
            Parts = new List<Part> { new Part { Text = largeDocument } }
        }
    },
    Ttl = new Duration { Seconds = 3600 }
};

var cache = await cachingClient.CreateCachedContentAsync(cachedContent);

// Use cached content with GenerativeModel
var model = new GenerativeModel(platform, "models/gemini-2.5-flash")
{
    CachedContent = cache
};

// Make multiple queries using the same cached context
var response = await model.GenerateContentAsync("What are the main features?");
```

## Detailed Examples

### Example 1: Basic CachedContent Creation and Management

```csharp
using GenerativeAI;
using GenerativeAI.Clients;
using GenerativeAI.Types;

// Initialize the platform and client
var platform = new GoogleAIPlatformAdapter("YOUR_API_KEY");
var cachingClient = new CachingClient(platform);

// Create cached content with a long document
var longDocument = await File.ReadAllTextAsync("path/to/long-document.txt");

var cachedContent = new CachedContent
{
    DisplayName = "Product Documentation Cache",
    Model = "models/gemini-2.0-flash", // Must match the model you'll use later
    Contents = new List<Content>
    {
        new Content
        {
            Role = "user",
            Parts = new List<Part>
            {
                new Part { Text = longDocument }
            }
        }
    },
    // Optional: Set TTL (time-to-live) - cache expires after this duration
    Ttl = new Duration { Seconds = 3600 } // 1 hour
};

// Create the cache
var createdCache = await cachingClient.CreateCachedContentAsync(cachedContent);
Console.WriteLine($"Cache created: {createdCache.Name}");
Console.WriteLine($"Expires at: {createdCache.ExpireTime}");
Console.WriteLine($"Token count: {createdCache.UsageMetadata?.TotalTokenCount}");
```

### Example 2: Create Cache with System Instructions

```csharp
// Create cached content with system instructions
var cachedContentWithInstructions = new CachedContent
{
    DisplayName = "Customer Support Bot Cache",
    Model = "models/gemini-2.5-flash",
    SystemInstruction = new Content
    {
        Parts = new List<Part>
        {
            new Part
            {
                Text = "You are a helpful customer support agent. Be professional and concise."
            }
        }
    },
    Contents = new List<Content>
    {
        new Content
        {
            Role = "user",
            Parts = new List<Part>
            {
                new Part { Text = "Company policies and FAQs:\n\n[Large document content here]" }
            }
        }
    },
    Ttl = new Duration { Seconds = 7200 } // 2 hours
};

var cache = await cachingClient.CreateCachedContentAsync(cachedContentWithInstructions);
```

### Example 3: Using CachedContent with GenerativeModel

```csharp
using GenerativeAI.Models;

// After creating cached content, use it with GenerativeModel
var model = new GenerativeModel(platform, "models/gemini-2.0-flash")
{
    CachedContent = createdCache // Set the cached content
};

// Now make requests - the cached content will be used as context
var response1 = await model.GenerateContentAsync("What are the main features of this product?");
Console.WriteLine(response1.Text);

// Make another request - uses the same cached context
var response2 = await model.GenerateContentAsync("What is the pricing structure?");
Console.WriteLine(response2.Text);

// The cached content is automatically included, saving tokens and time
```

### Example 4: List and Retrieve Cached Content

```csharp
// List all cached contents
var cachedList = await cachingClient.ListCachedContentsAsync(pageSize: 10);

foreach (var item in cachedList.CachedContents)
{
    Console.WriteLine($"Name: {item.Name}");
    Console.WriteLine($"Display Name: {item.DisplayName}");
    Console.WriteLine($"Model: {item.Model}");
    Console.WriteLine($"Created: {item.CreateTime}");
    Console.WriteLine($"Expires: {item.ExpireTime}");
    Console.WriteLine($"---");
}

// Retrieve a specific cached content
var specificCache = await cachingClient.GetCachedContentAsync("cachedContents/your-cache-id");
Console.WriteLine($"Retrieved cache: {specificCache.DisplayName}");
```

### Example 5: Update Cached Content (Extend TTL)

```csharp
// Update the cache to extend its expiration time
var updateRequest = new CachedContent
{
    Ttl = new Duration { Seconds = 7200 } // Extend to 2 hours
};

var updatedCache = await cachingClient.UpdateCachedContentAsync(
    cacheName: createdCache.Name,
    cachedContent: updateRequest,
    updateMask: "ttl" // Only update the TTL field
);

Console.WriteLine($"Cache updated. New expiration: {updatedCache.ExpireTime}");
```

### Example 6: Delete Cached Content

```csharp
// Delete cached content when no longer needed
await cachingClient.DeleteCachedContentAsync(createdCache.Name);
Console.WriteLine("Cache deleted successfully");
```

### Example 7: Complete RAG Implementation with Cached Context

```csharp
using GenerativeAI;
using GenerativeAI.Clients;
using GenerativeAI.Models;
using GenerativeAI.Types;

public class CachedContentExample
{
    public static async Task Main()
    {
        // Setup
        var apiKey = Environment.GetEnvironmentVariable("GOOGLE_API_KEY");
        var platform = new GoogleAIPlatformAdapter(apiKey);
        var cachingClient = new CachingClient(platform);

        try
        {
            // 1. Load large context (e.g., documentation, book, etc.)
            var largeContext = await LoadLargeDocumentAsync();

            // 2. Create cached content
            var cachedContent = new CachedContent
            {
                DisplayName = "Product Documentation",
                Model = "models/gemini-2.5-flash",
                SystemInstruction = new Content
                {
                    Parts = new List<Part>
                    {
                        new Part { Text = "You are a technical documentation expert." }
                    }
                },
                Contents = new List<Content>
                {
                    new Content
                    {
                        Role = "user",
                        Parts = new List<Part>
                        {
                            new Part { Text = $"Documentation:\n\n{largeContext}" }
                        }
                    }
                },
                Ttl = new Duration { Seconds = 3600 } // 1 hour
            };

            var cache = await cachingClient.CreateCachedContentAsync(cachedContent);
            Console.WriteLine($"✓ Cache created: {cache.Name}");
            Console.WriteLine($"✓ Cached tokens: {cache.UsageMetadata?.TotalTokenCount}");

            // 3. Use cached content for multiple queries
            var model = new GenerativeModel(platform, "models/gemini-2.5-flash")
            {
                CachedContent = cache
            };

            // Query 1
            var response1 = await model.GenerateContentAsync(
                "Summarize the main features mentioned in the documentation"
            );
            Console.WriteLine($"\nQuery 1: {response1.Text}");

            // Query 2 - reuses the same cached context
            var response2 = await model.GenerateContentAsync(
                "What are the system requirements?"
            );
            Console.WriteLine($"\nQuery 2: {response2.Text}");

            // Query 3 - still using cached context
            var response3 = await model.GenerateContentAsync(
                "Provide installation instructions"
            );
            Console.WriteLine($"\nQuery 3: {response3.Text}");

            // 4. Clean up
            await cachingClient.DeleteCachedContentAsync(cache.Name);
            Console.WriteLine("\n✓ Cache deleted");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }

    private static async Task<string> LoadLargeDocumentAsync()
    {
        // Load from file, URL, or database
        using var httpClient = new HttpClient();
        return await httpClient.GetStringAsync(
            "https://storage.googleapis.com/generativeai-downloads/data/a11.txt"
        );
    }
}
```

### Example 8: Cache with Multiple Documents

```csharp
// Cache multiple documents/files
var multiDocCache = new CachedContent
{
    DisplayName = "Multi-Document Cache",
    Model = "models/gemini-2.5-pro",
    Contents = new List<Content>
    {
        new Content
        {
            Role = "user",
            Parts = new List<Part>
            {
                new Part { Text = "Document 1: Product Specifications\n\n" + doc1 },
            }
        },
        new Content
        {
            Role = "model",
            Parts = new List<Part>
            {
                new Part { Text = "I've processed the product specifications." }
            }
        },
        new Content
        {
            Role = "user",
            Parts = new List<Part>
            {
                new Part { Text = "Document 2: User Manual\n\n" + doc2 }
            }
        }
    },
    Ttl = new Duration { Seconds = 7200 }
};

var multiCache = await cachingClient.CreateCachedContentAsync(multiDocCache);
```

### Example 9: Error Handling Best Practices

```csharp
public async Task<CachedContent?> CreateCacheWithRetry(
    CachingClient client,
    CachedContent content)
{
    try
    {
        var cache = await client.CreateCachedContentAsync(content);
        return cache;
    }
    catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.TooManyRequests)
    {
        Console.WriteLine("Rate limited. Waiting before retry...");
        await Task.Delay(TimeSpan.FromSeconds(5));
        return await client.CreateCachedContentAsync(content);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Failed to create cache: {ex.Message}");
        return null;
    }
}
```

### Example 10: Using Cache with Vertex AI

```csharp
using GenerativeAI;
using GenerativeAI.Clients;
using GenerativeAI.Types;

// Initialize Vertex AI platform
var platform = new VertexAIPlatformAdapter(
    projectId: "your-project-id",
    region: "us-central1"
);

var cachingClient = new CachingClient(platform);

// Create cached content for Vertex AI
var cachedContent = new CachedContent
{
    DisplayName = "Vertex AI Documentation Cache",
    Model = "gemini-2.5-flash", // Vertex AI model format
    Contents = new List<Content>
    {
        new Content
        {
            Role = "user",
            Parts = new List<Part>
            {
                new Part { Text = largeDocument }
            }
        }
    },
    Ttl = new Duration { Seconds = 3600 },
    // Optional: Customer-managed encryption key
    KmsKeyName = "projects/your-project/locations/us-central1/keyRings/your-ring/cryptoKeys/your-key"
};

var cache = await cachingClient.CreateCachedContentAsync(cachedContent);
```

## Key Benefits of Using CachedContent

1. **Cost Savings**: Cached tokens are charged at a significantly lower rate than regular input tokens
2. **Performance**: Faster response times since the context doesn't need to be reprocessed
3. **Consistency**: Same context across multiple requests
4. **Large Context**: Can cache very large documents (up to the model's context limit)
5. **Reduced Latency**: Pre-processed content eliminates redundant computation

## Critical Considerations

- **Model Matching**: Cached content model must exactly match the `GenerativeModel`'s model specification
- **Tool Restrictions**: Cannot use grounding, Google Search, or code execution tools with cached content
- **Token Economics**: Cached tokens are charged at significantly reduced rates compared to regular input tokens
- **TTL Management**: Cached content automatically expires; extend expiration using `UpdateCachedContentAsync`
- **Context Limits**: Maximum cache size respects model's total context window
- **Update Constraints**: Only `ttl` and `expireTime` fields can be modified after creation
- **Immutability**: Content, system instructions, tools, and model cannot be changed after creation
- **Authentication**: Requires valid Gemini API key or Vertex AI authentication credentials
- **Cost Structure**: Creating and storing cache incurs costs; evaluate usage patterns for cost-effectiveness

## Use Cases

**Optimal for:**
- Large document analysis with multiple queries
- Retrieval-Augmented Generation (RAG) implementations
- Multi-turn conversations with consistent context
- Code repository analysis
- Long-form content summarization workflows
- Customer support bots with extensive knowledge bases
- Educational applications with textbook content
- Legal document review and analysis
- Medical literature research and Q&A

**Not Recommended for:**
- Single-use queries (cost-ineffective)
- Frequently changing contexts (requires recreating cache)
- Real-time tool integration requirements (grounding, search restrictions)
- Small context sizes (under 32,768 tokens)
- Short-lived sessions (cache creation overhead)

## Cost Optimization Tips

1. **Batch Queries**: Maximize the number of queries per cache to amortize creation costs
2. **Monitor TTL**: Set appropriate TTL based on usage patterns; avoid premature expiration
3. **Token Threshold**: Only cache contexts larger than 32,768 tokens for cost efficiency
4. **Reuse Strategy**: Maintain cache for recurring query patterns rather than one-off requests
5. **Cleanup**: Delete caches when no longer needed to avoid storage costs

## API Documentation

Complete reference available through official [Gemini API Caching Documentation](https://ai.google.dev/api/caching) for `CachedContent` objects, `ListCachedContentsResponse` structures, and all caching-related methods in the project's API documentation.

## Additional Resources

- [Context Caching Guide](https://ai.google.dev/gemini-api/docs/caching)
