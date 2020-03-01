Welcome to the citect wiki!

## 1) Samples
### a) Read and Write tags
```c#
using (var ctApi = new CtApi())
{
     ctApi.Open();
     ctApi.TagWrite("MyTagName", "MyTagValue");
     var myTag = ctApi.TagRead("MyTagName");
}
```
