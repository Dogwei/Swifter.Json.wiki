```C#
    // XObjectRW 同样支持通过特性定制行为。
    [RWObject(IgnoreCace = RWBoolean.Yes)]
    public class Demo
    {
        [RWFormat("000")]
        public int Id { get; set; }

        public string Name { get; set; }

        public static void Main()
        {
            // 默认情况下，ValueInterface 的默认对象接口类型是 FastObjectInterface<>。
            // 若想改为 XObjectInterface<> 可以如下设置。
            // 首先引入 Nuget 包 Swifter.Reflection。
            // 然后在程序初始化时执行此句就可以了。
            ValueInterface.DefaultObjectInterfaceType = typeof(XObjectInterface<>);
            // XObjectRW 和 FastObjectRW 使用起来并无区别。
            // XObjectRW 是纯 C# 代码 + 反射 + 委托实现。功能更强大并在少次使用时内存占用较少，适合客户端使用。
            // FastObjectRW 是几乎是纯 IL 生成，性能极高，首次使用初始化耗时较长，但内存占用也不是很大，非常适合服务端使用。
            // 其实在客户端使用 FastObjectRW 也没有任何毛病，即使您的客户端有成千上万个实体类，FastObjectRW 内存占用也不会超过 300MB。
            // 相比 Newtonsoft，不管是 FastObjectRW 还是 XObjectRW，它们的内存占用都要小得多！性能也要快得多！

            var obj = new Demo { Id = 1, Name = "Dogwei" };

            var json = JsonFormatter.SerializeObject(obj);

            obj = JsonFormatter.DeserializeObject<Demo>(json);

            Console.WriteLine(json);
            // {"Id":"001","Name":"Dogwei"}
        }
    }

```