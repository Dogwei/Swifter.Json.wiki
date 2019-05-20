### 方式一：
#### 此方式通过 JsonFormatterOptions 配置。
#### 此配置支持所有结构类型，包括 class, dictionary, list, datatable 等...
```C#
    public class Demo
    {
        public static void Main()
        {
            // 主要代码：
            var jsonFormatter = new JsonFormatter(
                  JsonFormatterOptions.IgnoreNull // 忽略 Null 值
                | JsonFormatterOptions.IgnoreZero // 忽略基础类型的 0 值
                | JsonFormatterOptions.IgnoreEmptyString // 忽略字符串 "" 值
                );

            var dic = new Dictionary<string, object>
            {
                { "TestZero", 0 },
                { "TestEmptyString", "" },
                { "TestNull", null },
                { "TestNonZero", 1 },
                { "TestNonEmptyString", "Dogwei" },
                { "TestNonNull", new object() }
            };

            Console.WriteLine(jsonFormatter.Serialize(dic));
            // Output: {"TestNonZero":1,"TestNonEmptyString":"Dogwei","TestNonNull":"System.Object"}

            var list = dic.Values.ToList();

            // 考虑到数组索引等因素，数组默认不启动筛选。
            Console.WriteLine(jsonFormatter.Serialize(list));
            // Output: [0,"",null,1,"Dogwei","System.Object"]

            // 重点：
            jsonFormatter.Options |= JsonFormatterOptions.ArrayOnFilter; // 数组启动筛选

            Console.WriteLine(jsonFormatter.Serialize(list));
            // [1,"Dogwei","System.Object"]
        }
    }
```
### 方式二：
#### 此方式通过特性实现，只支持实体类或结构 (Entity class/struct)。
#### 此配置会忽略所有类型的 default 值, 比如: default(int) = 0, default(string) = null。
#### 此配置不会忽略空字符串 (EmptyString: "")。
#### 此配置不会忽略嵌套的对象或结构中的 default 值，除非它耶配置了该特性。
```C#
    // 主要代码：
    [RWObject(SkipDefaultValue = RWBoolean.Yes)]
    public class Demo
    {
        public int TestZero { get; set; } = 0;
        public int TestNonZero { get; set; } = 1;

        public string TestEmptyString { get; set; } = "";
        public string TestNonEmptyString { get; set; } = "Dogwei";

        public object TestNull { get; set; } = null;
        public object TestNonNull { get; set; } = new object();

        public TestStruct TestEmptyStruct { get; set; }
        public TestStruct TestNonEmptyStruct { get; set; } = new TestStruct() { TypeCode = TypeCode.Int64, TypeName = typeof(long).Name };

        public static void Main()
        {
            var obj = new Demo();

            var json = JsonFormatter.SerializeObject(obj, JsonFormatterOptions.Indented);

            Console.WriteLine(json);
            /*
             * Output: 
             * {
             *   "TestEmptyString": "",
             *   "TestNonEmptyString": "Dogwei",
             *   "TestNonEmptyStruct": {
             *     "TestNull": null,
             *     "TypeCode": "Int64",
             *     "TypeName": "Int64"
             *   },
             *   "TestNonNull": "System.Object",
             *   "TestNonZero": 1
             * }
            **/
        }

        public struct TestStruct
        {
            public TypeCode TypeCode { get; set; }

            public string TypeName { get; set; }

            public object TestNull { get; set; }
        }
    }
```
### 方式三：
#### 很多时候我们都需要为已定义的类型/结构配置项行为。
#### 此方式效果同上。
#### 此方式优先级比方式二低。
```C#
    public class Demo
    {
        public int TestZero { get; set; } = 0;
        public int TestNonZero { get; set; } = 1;

        public string TestEmptyString { get; set; } = "";
        public string TestNonEmptyString { get; set; } = "Dogwei";

        public object TestNull { get; set; } = null;
        public object TestNonNull { get; set; } = new object();

        public static void Main()
        {
            // 主要代码：
            // 注意：配置 FastObjectRW<T>.CurrentOptions 必须在第一次调用 FastObjectRW<T>.Create() 之前！
            // Swifter.Json 每次序列化或反序列化一个对象时都会调用 FastObjectRW<T>.Create()。
            FastObjectRW<Demo>.CurrentOptions |= FastObjectRWOptions.SkipDefaultValue;

            var obj = new Demo();

            var json = JsonFormatter.SerializeObject(obj, JsonFormatterOptions.Indented);

            Console.WriteLine(json);

            /*
             * Output: 
             * {
             *   "TestEmptyString": "",
             *   "TestNonEmptyString": "Dogwei",
             *   "TestNonNull": "System.Object",
             *   "TestNonZero": 1
             * }
            **/
        }
    }
```