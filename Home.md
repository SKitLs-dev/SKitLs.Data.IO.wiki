# SKitLs.Data.IO

Welcome to the SKitLs.Data.IO project! If you're tired of the complexities involved in changing data storage methods and implementing data import/export in various formats, this project is for you. We understand how tedious this can be, and we've created SKitLs.Data.IO to simplify working with files on your computer.

# Contents

- [Problem](#Problem)
- [Solution](#Solution)
- [Key Interfaces](#Key-Interfaces)
- [Implementations](#Implementations)
  - [HotIO](#HotIO)
- [Usage Examples](#Usage-Examples)
- [Conclusion](#Conclusion)

# Problem

Frequent changes in data storage methods can require significant effort to adapt a project. When your product needs to support data import/export in different formats, it becomes a real headache: manually writing all these mappings takes a lot of time and effort.

# Solution

We have developed a unified way of working with files, which greatly simplifies these tasks. The SKitLs.Data.IO project provides four basic interfaces:

- `IDataReader`
- `IDataReader<TData> : IDataReader`
- `IDataWriter`
- `IDataWriter<TData> : IDataWriter`

These interfaces allow your classes to load and save data through a single interface, making it much easier to switch implementations. You only need to replace the class instance, and your project will continue to work without requiring significant changes in the code.

# Key Interfaces

- `IDataReader` - Generic interface for reading data.
- `IDataReader<TData>` - Interface for reading data of a specific type.
- `IDataWriter` - Generic interface for writing data.
- `IDataWriter<TData>` - Interface for writing data of a specific type.

These interfaces work like DI/IoC solutions but focus on simplicity and convenience. Your classes interact with data through a single interface, and changing the specific implementation takes only a few actions.

# Implementations

Currently, the project includes classes for working with various data types and formats:

- DBContext: Reading and writing data to a database via Entity Framework.
- Excel: Reading and writing data in Excel format (using `EPPlus`).
- JSON: Reading and writing data in JSON format (using `Newtonsoft.Json`).

## HotIO

Additionally, we have added the `HotIO` class so you can read and save data without additional calls to serializers and other tools. The HotIO class currently provides static methods for working with JSON files, simplifying this process to a single function call:

```C#
HotIO.SaveJson(object obj, string path);
HotIO.LoadJson(out object obj, string path);
HotIO.Json<T>(this T obj);
HotIO.Save(this string text, string path);
```

```C#
var result = /*...*/;
result.Json().Save(path);
```

The listed methods support asynchronous operations.

- SaveJson(object obj, string path): Saves an object to the specified file in JSON format.
- LoadJson(string path): Loads an object from the specified JSON file.
- LoadJson(string path): Loads an object of the specified type from a JSON file.
- Json(this T obj): Converts an object to a JSON string representation.
- Save(this string text, string path): Saves a string to the specified file.

# Usage Examples

Working with DbContext

[Working with Excel](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel)

Working with JSON

# Conclusion

SKitLs.Data.IO is your assistant in simplifying data handling. Forget about complex mappings and adaptations to new data storage methods. Use our interfaces and classes for quick and convenient reading and writing of data in various formats. Join the project and make your data work simpler and more efficient.