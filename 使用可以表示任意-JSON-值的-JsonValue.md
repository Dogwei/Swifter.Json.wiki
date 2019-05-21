## 此例演示了 JsonValue 的基础用法。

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

            var dym = JsonFormatter.DeserializeObject<JsonValue>(json);

            Console.WriteLine(dym[0]["Name"].StringValue); // Dogwei
            Console.WriteLine(dym[1]["Name"]); // "sg"
            Console.WriteLine(dym[2]["Id"].Int32Value); // 3
            Console.WriteLine(dym[3]["Id"].Value); // 4
            Console.WriteLine(dym[4]["Data"]["Age"]); // 21
            Console.WriteLine(dym[4]["Data"]); // {"Age":21,"Sex":"Male"}
        }
    }
}
```

### JsonValue 有几点需要注意。（使用 dym 作为 JsonValue 的演示变量）
#### 1：当获取 dym["Abc"] 时，如果 "Abc" 不存在将不会引发异常，而是返回一个 Null。
#### 2：当获取 dym[100] 时，如果 100 超出了数组索引将引发异常。
#### 3：当 dym.IsObject == false 时，执行 dym["Abc"] 将会引发异常！
#### 4：当 dym.IsArray == false 时，执行 dym[0] 将会引发异常！
#### 5：当 dym.IsValue == false 时，执行 dym.Value 会引发异常！
#### 6：dym 所有以 Value 结尾的属性，内部都是调用 Value。
#### 7：dym 是只读的！但它仍然可以被序列化为 Json。