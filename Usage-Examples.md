_Package version (last review): 2.1.x_

# Contents

- [Entity Framework (DbContext)](#Entity-Framework)
- [JSON](#JSON)
- [Excel](#Excel) ([link to page](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel))

# Entity Framework

Unlike the complexities of writing custom mappers in [Excel](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel), Ef and JSON are fairly easy to implement.

```C#
public class Person : ModelDso<int>
{
    public int Id { get; set; }
    public override int GetId() => Id;
    public override void SetId(int id) => Id = id;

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

```C#
var context = new DbContext();
var reader = new DbReader<Foo>(context)
// Requires TId param (long)
var writer = new DbWriter<Foo, long>(context)
```

# JSON

Unlike the complexities of writing custom mappers in [Excel](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel), Ef and JSON are fairly easy to implement.

You can customize `JsonSerializerSettings`, provided for every built instance, within the `JsonIOBase.DefaultJsonSerializerSettings` static property,

You can see that the implementation is completely similar to the [Excel](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel#Use-Your-Custom-Reader-and-Writer) implementation except for the declaration of the reader and writer classes.

```C#
public class Person : ModelDso<int>
{
    public int Id { get; set; }
    public override int GetId() => Id;
    public override void SetId(int id) => Id = id;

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

```C#
var path = "test/io_test.json";

try
{
    var writer = new JsonWriter<Person, int>(path)
    {
        CreateNewFile = true,
    };

    var persons = new List<Person>
    {
        new Person(1, "John Doe", 30, "john.doe@example.com"),
        new Person(2, "Jane Smith", 25, "jane.smith@example.com")
    };

    if (!writer.WriteDataList(persons))
    {
        Console.WriteLine("Error on writing data.");
    }
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
    return;
}

try
{
    var reader = new JsonReader<Person>(path);
    var persons = reader.ReadData<Person>();
    Console.WriteLine(string.Join(',', persons));
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
```

The JSON result file

```JSON
[
  {
    "Id": 1,
    "Name": "John Doe",
    "Age": 30,
    "Email": "john.doe@example.com",
    "IsEnabled": true
  },
  {
    "Id": 2,
    "Name": "Jane Smith",
    "Age": 25,
    "Email": "jane.smith@example.com",
    "IsEnabled": true
  }
]
```

# Excel

See [Customizing-Excel page](https://github.com/SKitLs-dev/SKitLs.Data.IO/wiki/Customizing-Excel)