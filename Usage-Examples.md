# Contents

- [Entity Framework (DbContext)](#Entity-Framework)
- [JSON](#JSON)
- [Excel](#Excel) ([link to page]())

# Entity Framework

Unlike the complexities of writing custom mappers in Excel, Ef and JSON are fairly easy to implement.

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

Unlike the complexities of writing custom mappers in Excel, Ef and JSON are fairly easy to implement.

You can customize `JsonSerializerSettings`, provided for every built instance, within the `JsonIOBase.DefaultJsonSerializerSettings` static property,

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

# Excel