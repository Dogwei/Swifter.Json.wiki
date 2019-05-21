```C#
    public class Demo
    {
        public int Id { get; set; }

        public string Name { get; set; }

        public static void Main()
        {
            var dic = new Dictionary<string, string>
            {
                { "Id", "1" },
                { "Name", "Dogwei" }
            };

            var dicReader = RWHelper.CreateReader(dic).As<string>();
            var objWriter = RWHelper.CreateWriter<Demo>();

            // objWriter.Content = new Demo();
            objWriter.Initialize();

            // objWriter.Content.Id = dicReader["Id"].ReadInt32();
            // objWriter.Content.Name = dicReader["Name"].ReadString();
            RWHelper.Copy(dicReader, objWriter);

            Demo obj = RWHelper.GetContent<Demo>(objWriter);

            Console.WriteLine(JsonFormatter.SerializeObject(obj));
            // {"Id":1,"Name":"Dogwei"}

            // 反之亦然

            var objReader = RWHelper.CreateReader(obj);
            var dicWriter = RWHelper.CreateWriter(typeof(Dictionary<string, object>));

            dicWriter.Initialize();

            RWHelper.Copy(objReader, dicWriter);

            Console.WriteLine(JsonFormatter.SerializeObject(RWHelper.GetContent<object>(dicWriter)));
            // {"Id":1,"Name":"Dogwei"}
        }
    }
```