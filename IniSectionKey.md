Use attribute ignore exist property
```c#
public class Setting
{
        [IniSectionKey()]
        public string IP { set; get; }
        [IniSectionKey(Key ="DefaultPort")]
        public int Port { set; get; }
}
string ini_str = IniConvert.SerializeObject(setting);
/*
[Setting]
IP=127.0.0.1
DefaultPort=88
*/
```