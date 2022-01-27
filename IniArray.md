if property is object like list, default transform xml
```c#
public class Setting
{
    public string IP { set; get; }
    public int Port { set; get; }
    public List<TestItem> TestItems1 { set; get; }
}

string ini_str = IniConvert.SerializeObject(setting);

/*
[Setting]
IP=127.0.0.1
Port=88
TestItems1=<?xml version="1.0" encoding="utf-8"?><ArrayOfTestItem xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"><TestItem><Exe>A.exe</Exe><Command>qq</Command></TestItem><TestItem><Exe>B.bat</Exe><Command /></TestItem><TestItem><Exe>taskmgr.exe</Exe></TestItem></ArrayOfTestItem>
*/
```
if you add IniArray attribute to this property
```c#
public class Setting
{
    public string IP { set; get; }
    public int Port { set; get; }
    [IniArray(Name ="Test")]
    public List<TestItem> TestItems1 { set; get; }
}

Setting setting = new Setting()
{
    IP = "127.0.0.1",
    Port = 88,
    TestItems1 = new List<TestItem>()
    {
        new TestItem(){Exe = "A.exe", Command="qq"},
        new TestItem(){Exe="B.bat", Command=""},
        new TestItem(){Exe="taskmgr.exe"}
    }
};

string ini_str = IniConvert.SerializeObject(setting);

/*
[Setting]
IP=127.0.0.1
Port=88

[Test_0]
Exe=A.exe
Command=qq

[Test_1]
Exe=B.bat
Command=

[Test_2]
Exe=taskmgr.exe

*/

```




