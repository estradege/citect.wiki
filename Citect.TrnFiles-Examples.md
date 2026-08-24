### 1) Read HST Trend File
```c#
using Citect.TrnFiles;
var hstFile = CitectTrnFiles.ReadHstFile(@"data\IO_AI_EX_0\Out\Out.HST");
```

### 2) Read DATA Trend Files
```c#
using Citect.TrnFiles;
var dataFile0 = CitectTrnFiles.ReadDataFile(@"data\IO_AI_EX_0\Out\Out.000");
var dataFile1 = CitectTrnFiles.ReadDataFile(@"data\IO_AI_EX_0\Out\Out.001");
var dataFile2 = CitectTrnFiles.ReadDataFile(@"data\IO_AI_EX_0\Out\Out.002");
```
