### 1：此例演示设置当访问不存在的属性时不引发异常。

```C#
    public class Demo
    {
        public int Id { get; set; }

        public static void Main()
        {
            // 默认情况下，当访问不存在的属性时将引发 MemberMissingException 异常。
            // 此配置设置此情况不引发异常而是跳过设置或取得 Null 值。
            // 注意：[RWObject] 特性同样可以设置此配置。
            FastObjectRW.DefaultOptions &= ~FastObjectRWOptions.NotFoundException; // 所有的类型生效
            FastObjectRW<Demo>.CurrentOptions &= ~FastObjectRWOptions.NotFoundException; // 仅 Demo 类和其派生类生效。

            var json = "{ Id: 123, Name: 'Dogwei' }";
            
            var obj = JsonFormatter.DeserializeObject<Demo>(json);

            json = JsonFormatter.SerializeObject(obj);

            Console.WriteLine(json);
            // {"Id":123}
        }
    }
```

### 2：此例演示设置当属性不含 get/set 方法时读取或设置该属性不引发异常。

```C#
    public class Demo
    {
        public int Id { get; }

        public string Name { get; }

        public static void Main()
        {
            // 默认情况下，当属性不含 get/set 方法时读取或设置该属性将引发 MemberAccessException 异常。
            // 此配置设置此情况不引发异常而是跳过设置或取得 Null 值。
            FastObjectRW.DefaultOptions &= ~(FastObjectRWOptions.CannotGetException | FastObjectRWOptions.CannotSetException);

            var json = JsonFormatter.SerializeObject(new { Id = 1, Name = "Dogwei" });
            
            var obj = JsonFormatter.DeserializeObject<Demo>(json);

            json = JsonFormatter.SerializeObject(obj);

            Console.WriteLine(json);
            // {"Id":0,"Name":null}
        }
    }
```