# Function Calling

**Parent Section:** [Features](https://github.com/gunpal5/Google_GenerativeAI/wiki#documentation)

## Introduction
Function calling allows you to extend the capabilities of Gemini by integrating your own custom functions. This feature lets Gemini call your code to retrieve information or perform actions based on user requests. This page explains how to define and use functions with Gemini using the Google Generative AI SDK for C#. This functionality requires the [`GenerativeAI.Tools`](https://www.nuget.org/packages/Google_GenerativeAI.Tools) NuGet package.

## Details
Integrating functions with Gemini involves several steps: defining the function interface, implementing the interface, creating tools and calls, and adding the tool to your `GenerativeModel`.

---

### 1. Defining the Function Interface
Create an interface that defines the functions you want to expose to Gemini.  
Use the [GenerateJsonSchema] attribute from the `GenerativeAI.Tools` package on your interface.  
Add [[Description]](https://gunpal5.github.io/generative-ai/search.html?SearchText=Description) attributes to your functions and their parameters to provide Gemini with information about their purpose.

```csharp
using GenerativeAI.Tools;
using System.ComponentModel; // For Description attribute

[GenerateJsonSchema()]
public interface IWeatherFunctions
{
    [Description("Get the current weather in a given location")]
    Weather GetCurrentWeather(
        [Description("The city and state, e.g. San Francisco, CA")]
        string location,
        Unit unit = Unit.Celsius);

    [Description("Get the current weather in a given location asynchronously")]
    Task<Weather> GetCurrentWeatherAsync(
        [Description("The city and state, e.g. San Francisco, CA")]
        string location,
        Unit unit = Unit.Celsius,
        CancellationToken cancellationToken = default);
}

public enum Unit
{
    Celsius,
    Fahrenheit,
    Imperial
}

public class Weather
{
    public string Location { get; set; } = string.Empty;
    public double Temperature { get; set; }
    public Unit Unit { get; set; }
    public string Description { get; set; } = string.Empty;
}
```
This example defines an interface `IWeatherFunctions` with two methods: `GetCurrentWeather` and `GetCurrentWeatherAsync`. The `[Description]` attributes provide context for Gemini. The `Unit` enum and `Weather` class define the data structures used by the functions.

---

### 2. Implementing the Interface
Create a class that implements the defined interface. This class will contain the actual logic for your functions.

```csharp
public class WeatherService : IWeatherFunctions
{
    public Weather GetCurrentWeather(string location, Unit unit = Unit.Celsius)
    {
        return new Weather
        {
            Location = location,
            Temperature = 30.0, // Replace with actual logic
            Unit = unit,
            Description = "Sunny", // Replace with actual logic
        };
    }

    public Task<Weather> GetCurrentWeatherAsync(string location, Unit unit = Unit.Celsius,
        CancellationToken cancellationToken = default)
    {
        return Task.FromResult(new Weather
        {
            Location = location,
            Temperature = 22.0, // Replace with actual logic
            Unit = unit,
            Description = "Sunny", // Replace with actual logic
        });
    }
}
```
This example implements the `IWeatherFunctions` interface. The methods provide placeholder implementations; you should replace these with your actual logic.

---

### 3. Creating Tools and Calls
Use the [[AsTools]](https://gunpal5.github.io/generative-ai/search.html?SearchText=AsTools) and [[AsCalls]](https://gunpal5.github.io/generative-ai/search.html?SearchText=AsCalls) extension methods (from the `GenerativeAI.Tools` package) on an instance of your implemented class to create the necessary tools and calls objects. Then create a `GenericFunctionTool` instance, passing the tools and calls.

```csharp
var service = new WeatherService();
var tools = service.AsTools();
var calls = service.AsCalls();
var tool = new GenericFunctionTool(tools, calls);
```

---

### 4. Adding the Tool to the Model
Add the created `GenericFunctionTool` to your `GenerativeModel` instance using the [[AddFunctionTool]](https://gunpal5.github.io/generative-ai/search.html?SearchText=AddFunctionTool) method.

```csharp
var model = new GenerativeModel(apiKey: "YOUR_API_KEY"); // Replace with your API key
model.AddFunctionTool(tool);
```

---

### 5. Function Calling Behavior
You can customize how Gemini interacts with your functions using the [[FunctionCallingBehaviour]](https://gunpal5.github.io/generative-ai/search.html?SearchText=FunctionCallingBehaviour) property of the `GenerativeModel`.

```csharp
model.FunctionCallingBehaviour = new FunctionCallingBehaviour 
{ 
    AutoCallFunction = false, // Gemini will suggest the function call but not execute it automatically.
    AutoReplyFunction = true,  // Gemini will automatically generate a response after the function call.
    AutoHandleBadFunctionCalls = false // Gemini will not attempt to handle errors from incorrect calls.
};
```
- **FunctionEnabled**: Enables or disables function calling.  
- **AutoCallFunction**: If true, Gemini will automatically call the identified function. If false, Gemini will suggest the function call in the response, and you may choose to execute the function yourself.  
- **AutoReplyFunction**: If true, Gemini will attempt to generate a response after the function call. If false, Gemini will return the result of the function call, and you may construct your own response.  
- **AutoHandleBadFunctionCalls**: If true, Gemini will attempt to handle errors from incorrect function calls.

---

### 6. Making a Request
Make a request to Gemini that would trigger one of your functions.

```csharp
var result = await model.GenerateContentAsync("What is the weather in San Francisco today?");
Console.WriteLine(result.Text);
```
Gemini will analyze the request and, based on the descriptions you provided, may choose to call your function.

---

## Important Considerations
1. **API Key**: Ensure you have a valid API key set for your `GenerativeModel`.  
2. **Tool Package**: Make sure to install the `GenerativeAI.Tools` NuGet package.  
3. **Error Handling**: Implement robust error handling in your function implementations.  
4. **Asynchronous Functions**: Using `async` and `await` is recommended for functions that perform I/O operations.  
5. **Function Calling Behaviour**: Adjust the `FunctionCallingBehaviour` to control how Gemini interacts with your functions.

---

## API Reference
- [[GenericFunctionTool]](https://gunpal5.github.io/generative-ai/search.html?SearchText=GenericFunctionTool)  
- [[AddFunctionTool]](https://gunpal5.github.io/generative-ai/search.html?SearchText=AddFunctionTool)  
- [[FunctionCallingBehaviour]](https://gunpal5.github.io/generative-ai/search.html?SearchText=FunctionCallingBehaviour)  
- [[GenerateContentAsync]](https://gunpal5.github.io/generative-ai/search.html?SearchText=GenerateContentAsync)