Use attribute ignore exist property

```c#
[IniSection(Name = "Address")]
public class Setting
{
    public string IP { set; get; }
    public int Port { set; get; }
}
string ini_str = IniConvert.SerializeObject(setting);
/*
[Address]
IP=127.0.0.1
Port=88
*/
```