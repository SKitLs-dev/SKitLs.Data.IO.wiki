_Package version (last review): 2.1.x_

# HotIO Class (Beta)

`HotIO` is a static class providing utility methods for saving and loading data to and from files.

It supports operations for plain text and JSON data currently, and includes both synchronous and asynchronous methods.

# Contents
- [Features](#Features)
- [Usage](#Usage)
  - [File Path Management](#File-Path-Management)
  - [Text Operations](#Text-Operations)
  - [JSON Operations](#JSON-Operations)
  - [Plain Text Operations](#Plain-Text-Operations)
- [Notes](#Notes)

# Features

- **File Path Management**: Automatically appends a `.json` extension if not provided.
- **File I/O Operations**: Synchronously and asynchronously save and load text and JSON data.
- **JSON Serialization/Deserialization**: Save and load objects in JSON format with customizable settings.

_[Back to contents](#Contents)_


# Usage

## File Path Management

- **`FitJsonPath()`**: Ensures that a file path ends with `.json`. Set `JsonExtension` to `null` to disable this function.

```C#
string path = HotIO.FitJsonPath("data"); // Results in "data.json"

HotIO.JsonExtension = null; // Disable
string path = HotIO.FitJsonPath("data"); // Results in "data"
```

_[Back to contents](#Contents)_


## Text Operations

- `Save() / SaveAsync()`: Synchronously or asynchronously saves a string to a file.

```C#
string content = "Hello, world!";
content.Save("hello.txt"); // Synchronously saves content to hello.txt
await content.SaveAsync("hello_async.txt"); // Asynchronously saves content to hello_async.txt
```

- `Load() / LoadAsync()`: Synchronously or asynchronously Loads the content of a file as a string.

```C#
string loadedContent = HotIO.Load("hello.txt");
string loadedContent = await HotIO.LoadAsync("hello_async.txt");
```

_[Back to contents](#Contents)_


## JSON Operations

_Based on [Newtonsoft.Json](https://www.newtonsoft.com/json)_

Use `JsonSerializerSettings` property to change JSON serializer behavior.

All methods supports [auto-extension fitting](#File-Path-Management)

---

- `SaveJson() / SaveJsonAsync()`: Saves an object to a file in JSON format.

```C#
var data = new { Name = "Alice", Age = 30 };
HotIO.SaveJson(data, "data.json"); // Synchronously saves object as JSON
await HotIO.SaveJsonAsync(data, "data_async.json"); // Asynchronously saves object as JSON
```

- `LoadJson() / LoadJsonAsync()`: Loads an object from a JSON file.

```C#
var obj = HotIO.LoadJson("data.json");
var obj = await HotIO.LoadJsonAsync("data_async.json");
```

- `LoadJson<T>() / LoadJsonAsync<T>()`: Loads an object of a specified type from a JSON file.

```C#
var person = HotIO.LoadJson<Person>("person.json");
var person = await HotIO.LoadJsonAsync<Person>("person_async.json");
```

- `Json<T>()`: Converts an object to its JSON string representation.

```C#
string jsonString = data.Json(); // Serializes object to JSON string
```

_[Back to contents](#Contents)_


## Plain Text Operations

- `LoadLines() / LoadLinesAsync()`: Loads the content of a file as a list of lines.

```C#
List<string> lines = HotIO.LoadLines("lines.txt");
List<string> lines = await HotIO.LoadLinesAsync("lines_async.txt");
```

- `SaveLines() / SaveLinesAsync()`: Saves a collection of lines to a file.

```C#
var lines = new List<string> { "Line 1", "Line 2" };
HotIO.SaveLines(lines, "lines.txt");
await HotIO.SaveLinesAsync(lines, "lines_async.txt");
```

---

- `LoadPairs() / LoadPairsAsync()`: Loads key-value pairs from a file where each line contains a pair separated by a specified separator.

```C#
var pairs = HotIO.LoadPairs("pairs.txt", "=");
var pairs = await HotIO.LoadPairsAsync("pairs_async.txt", "=");
```

- `SavePairs() / SavePairsAsync()`: Saves a collection of key-value pairs to a file.

```C#
var pairs = new Dictionary<string, string> { { "key1", "value1" }, { "key2", "value2" } };
HotIO.SavePairs(pairs, "pairs.txt");
await HotIO.SavePairsAsync(pairs, "pairs_async.txt");
```

_[Back to contents](#Contents)_


# Notes

- Beta: This class is marked as beta (via `Obsolete`) and may not be fully tested.
- Error Handling: Methods throw exceptions for invalid paths, file I/O errors, or JSON serialization/deserialization issues.

_[Back to contents](#Contents)_