### 1) Read and Write tags
```c#
using (var ctApi = new CtApi())
{
     ctApi.SetCtApiDirectory(@"C:\Program Files (x86)\AVEVA Plant SCADA\Bin\Bin (x64)");
     ctApi.Open();
     ctApi.TagWrite("MyTagName", "MyTagValueAsString");
     var myTag = ctApi.TagRead("MyTagName");
}
```

### 2) Execute CiCode function
```c#
using (var ctApi = new CtApi())
{
     ctApi.SetCtApiDirectory(@"C:\Program Files (x86)\AVEVA Plant SCADA\Bin\Bin (x64)");
     ctApi.Open();
     var result = ctApi.Cicode("PageDisplay(Alarm)");
}
```

### 3) Get database objects
```c#
using (var ctApi = new CtApi())
{
     ctApi.SetCtApiDirectory(@"C:\Program Files (x86)\AVEVA Plant SCADA\Bin\Bin (x64)");
     ctApi.Open();
     var alarms = ctApi.Find("Alarm", "TAG=BP12*", "", "TAG", "NAME", "DESC");
     foreach (var alarm in alarms)
     {
          Console.WriteLine($"TAG={alarm["TAG"]}, NAME={alarm["NAME"]}, DESC={alarm["DESC"]}");
     }
}
```

### 4) Get trend data
```c#
using (var ctApi = new CtApi())
{
     ctApi.SetCtApiDirectory(@"C:\Program Files (x86)\AVEVA Plant SCADA\Bin\Bin (x64)");
     ctApi.Open();
     var trends = ctApi.TrnQuery(
       starttime: DateTime.Now.AddHours(-1),
       endtime: DateTime.Now,
       period: 300,
       tagName: "LOOP_5_PV",
       displayMode: DisplayMode.Get(Ordering.OldestToNewest, Condense.Mean, Stretch.Step, 0, BadQuality.Zero, Raw.None),
       dataMode: 1,
       cluster: "Cluster1");
}
```
