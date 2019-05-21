## 此例演示了如何使用 JsonValue 的 Dynamic 接口。

```C#
using Swifter.Json;
using System;
using System.Collections.Generic;

namespace Test
{
    public class Demo
    {
        public static void Main()
        {
            var list = new List<Dictionary<string, object>>
            {
                { new Dictionary<string, object>() { { "Id", 1},{ "Name", "Dogwei"} }},
                { new Dictionary<string, object>() { { "Id", 2},{ "Name", "sg"} }},
                { new Dictionary<string, object>() { { "Id", 3},{ "Name", "cxw"} }},
                { new Dictionary<string, object>() { { "Id", 4},{ "Name", "eway"} }},
                { new Dictionary<string, object>() { { "Id", 5},{ "Name", "Xinwei Chen"}, { "Data", new Dictionary<string, object> { { "Age", 21 }, { "Sex", "Male" } } } }},
            };

            var json = JsonFormatter.SerializeObject(list);

            dynamic dym = JsonFormatter.DeserializeObject<JsonValue>(json);

            Console.WriteLine(dym[0].Name); // Dogwei
            Console.WriteLine(dym[1].Name); // sg
            Console.WriteLine(dym[2].Id); // 3
            Console.WriteLine(dym[3].Id); // 4
            Console.WriteLine(dym[4].Data.Age); // 21
        }
    }
}
```