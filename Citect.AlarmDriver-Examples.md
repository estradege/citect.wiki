### 1) Using the AlarmDbConnection
```c#
using (var db = new AlarmDbConnection("AlarmServer1", "127.0.0.1", 5482))
{
     var result = db.Query("SELECT * FROM CiAlarmObject");
}
```

### 2) Using the AlarmDbService
```c#
var service = new AlarmDbService("AlarmServer1", "127.0.0.1", 5482);
var alarms = await service.GetAlarmsAsync();
var lastAlarms = await service.GetLastAlarmsAsync();
var events = await service.GetEventJournalAsync(DateTime.Now.AddDays(-1), DateTime.Now);
```