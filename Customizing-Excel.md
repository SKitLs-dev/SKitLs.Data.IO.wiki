# Contents

- [Classes Review](#Classes-Review)
- [**Important** note about EPPlus](#License-Context-for-EPPlus)
- [Step-by-step guide](#Step-by-step-guide)
  - [Define Data Class](#Define-Your-Data-Class)
  - [Create the Excel Writer](#Create-the-Excel-Writer-for-Your-Data-Class)
  - [Create the Excel Reader](#Create-the-Excel-Reader-for-Your-Data-Class)
  - [Use Custom Reader and Writer](#Use-Your-Custom-Reader-and-Writer)


# Classes Review

_[Back to contents](#Contents)_


# License Context for EPPlus

The current project uses the EPPlus library for working with Excel files. EPPlus is an open-source library under the Polyform Noncommercial license, which requires users to set the license context before usage. This ensures compliance with the license terms, which allow for non-commercial usage only.

To use EPPlus in this project, you need to set the license context as shown in the example code below:

```C#
using OfficeOpenXml;

// Set the license context to non-commercial or commercial before using EPPlus
ExcelPackage.LicenseContext = LicenseContext.NonCommercial;

```

By setting the license context, you acknowledge and comply with the Polyform Noncommercial license terms. Ensure you have reviewed and understood the license conditions before proceeding with using EPPlus in your project.

_[Back to contents](#Contents)_


# Step-by-step guide

This guide will walk you through the process of creating custom Excel Reader and Writer classes for a data class, using a Person class as an example. The `Person` class represents a data object with properties for Id, Name, Age, and Email.

## Define Your Data Class

First, define the data class that you want to read from or write to an Excel file. Here is the `Person` class:

```C#
public class Person
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
    public string Email { get; set; }

    public Person(int id, string name, int age, string email)
    {
        Id = id;
        Name = name;
        Age = age;
        Email = email;
    }

    public override string ToString() => $"{Name} {Age} {Email}";
}
```

## Create the Excel Writer for Your Data Class

Create a class that inherits from [`ExcelWriterBase`](#Classes-Review) and implements the `Convert()` method to map data from an instance of your data class to an [`ExcelPartRow`](#Classes-Review).

```C#
public class PersonExcelWriter : ExcelWriterBase<Person>
{
    public PersonExcelWriter(string dataPath, string worksheetName, int startRow = 1, int startColumn = 1)
        : base(dataPath, worksheetName, startRow, startColumn)
    { }

    // Implementing the Convert method
    public override ExcelPartRow Convert(Person data)
    {
        // data.Id as row index
        var row = new ExcelPartRow(data.Id, StartColumn, StartColumn + 2);
        row.Add(data.Name);
        row.Add(data.Age.ToString());
        row.Add(data.Email);
        return row;
    }
}
```

## Create the Excel Reader for Your Data Class

Create a class that inherits from [`ExcelReaerBase`]((#Classes-Review)) and implements the `Convert()` method to map data from an [`ExcelPartRow`](#Classes-Review) to an instance of your data class.

```C#
public class PersonExcelReader : ExcelReaderBase<Person>
{
    public PersonExcelReader(string dataPath, string worksheetName, int startRow = 1, int startColumn = 1, int endColumn = 3, int emptyRowsBreakHit = 3)
        : base(dataPath, worksheetName, startRow, startColumn, endColumn, emptyRowsBreakHit)
    { }

    // Implementing the Convert method
    public override Person Convert(ExcelPartRow row)
    {
        string name = row[0];
        int age = int.Parse(row[1]);
        string email = row[2];
        return new Person(row.RowIndex, name, age, email);
    }
}
```

## Use Your Custom Reader and Writer

To read or write data using your custom Excel Reader and Writer, instantiate them and call the appropriate methods.

```C#
ExcelPackage.LicenseContext = LicenseContext.NonCommercial;
var path = "test/io_test.xlsx";

try
{
    var writer = new PersonExcelWriter(path, "Persons")
    {
        HandleInnerExceptions = false,
        CreateNewList = true,
    };

    var persons = new List<Person>
    {
        new Person(1, "John Doe", 30, "john.doe@example.com"),
        new Person(2, "Jane Smith", 25, "jane.smith@example.com")
    };

    if (!writer.WriteDataList(persons))
    {
        // Raised if HandleInnerExceptions = true, exception is not specified
        Console.WriteLine("Error on writing data.");
    }
}
catch (Exception e)
{
    // Raised if HandleInnerExceptions = false / default
    Console.WriteLine(e.Message);
    return;
}

try
{
    var reader = new PersonExcelReader(path, "Persons");
    var persons = reader.ReadData<Person>();
    Console.WriteLine(string.Join(',', persons));
    // >>> John Doe 30 john.doe@example.com,Jane Smith 25 jane.smith@example.com
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
```