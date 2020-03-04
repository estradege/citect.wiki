### 1) Read and Write tags
```c#
using (var ctApi = new CtApi())
{
     ctApi.Open();
     ctApi.TagWrite("MyTagName", "MyTagValueAsString");
     var myTag = ctApi.TagRead("MyTagName");
}
```

### 2) Execute CiCode function
```c#
using (var ctApi = new CtApi())
{
     ctApi.Open();
     var result = ctApi.Cicode("PageDisplay(Alarm)");
}
```

### 3) Get database objects
```c#
using (var ctApi = new CtApi())
{
     ctApi.Open();
     var alarms = ctApi.Find("Alarm", "TAG=BP12*", "", "TAG", "NAME", "DESC");
     foreach (var alarm in alarms)
          Console.WriteLine($"TAG={alarm["TAG"]}, NAME={alarm["NAME"]}, DESC={alarm["DESC"]}");
}
```
