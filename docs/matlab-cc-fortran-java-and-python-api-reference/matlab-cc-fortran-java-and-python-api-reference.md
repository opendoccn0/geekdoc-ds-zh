

# MATLAB®

C/C++、Fortran、Java 和 Python API 参考

# MATLAB®

R2023a

# 如何联系 MathWorks

最新消息：www.mathworks.com
销售与服务：www.mathworks.com/sales_and_services
用户社区：www.mathworks.com/matlabcentral
技术支持：www.mathworks.com/support/contact_us

电话：508-647-7000

The MathWorks, Inc.
1 Apple Hill Drive
Natick, MA 01760-2098

MATLAB® C/C++、Fortran、Java® 和 Python® API 参考
© 版权所有 1984-2023 The MathWorks, Inc.
本文档中描述的软件根据许可协议提供。仅可在许可协议条款下使用或复制该软件。未经 The MathWorks, Inc. 事先书面同意，不得以任何形式影印或复制本手册的任何部分。
联邦采购：本条款适用于美国联邦政府为、通过或代表其自身对程序和文档的所有采购。通过接受程序或文档的交付，政府特此同意本软件或文档符合 FAR 12.212、DFARS Part 227.72 和 DFARS 252.227-7014 中使用或定义的商业计算机软件或商业计算机软件文档的术语。因此，本协议的条款和条件，以及本协议中规定的权利，应适用于并管辖联邦政府（或为联邦政府或通过联邦政府采购的其他实体）对程序和文档的使用、修改、复制、发布、执行、显示和披露，并应取代任何冲突的合同条款或条件。如果本许可未能满足政府需求或在任何方面与联邦采购法不一致，政府同意将未使用的程序和文档退还给 The MathWorks, Inc.

# 商标

MATLAB 和 Simulink 是 The MathWorks, Inc. 的注册商标。有关其他商标列表，请参见 www.mathworks.com/trademarks。其他产品或品牌名称可能是其各自所有者的商标或注册商标。

# 专利

MathWorks 产品受一项或多项美国专利保护。更多信息，请参见 www.mathworks.com/patents。

# 修订历史

| 日期 | 类型 | 描述 |
|---|---|---|
| 1996年12月 | 首次印刷 | MATLAB 5（版本 8）新增 |
| 1997年5月 | 仅在线 | 为 MATLAB 5.1（版本 9）修订 |
| 1998年1月 | 仅在线 | 为 MATLAB 5.2（版本 10）修订 |
| 1999年1月 | 仅在线 | 为 MATLAB 5.3（版本 11）修订 |
| 2000年9月 | 仅在线 | 为 MATLAB 6.0（版本 12）修订 |
| 2001年6月 | 仅在线 | 为 MATLAB 6.1（版本 12.1）修订 |
| 2002年7月 | 仅在线 | 为 MATLAB 6.5（版本 13）修订 |
| 2003年1月 | 仅在线 | 为 MATLAB 6.5.1（版本 13SP1）修订 |
| 2004年6月 | 仅在线 | 为 MATLAB 7.0（版本 14）修订 |
| 2004年10月 | 仅在线 | 为 MATLAB 7.0.1（版本 14SP1）修订 |
| 2005年3月 | 仅在线 | 为 MATLAB 7.0.4（版本 14SP2）修订 |
| 2005年9月 | 仅在线 | 为 MATLAB 7.1（版本 14SP3）修订 |
| 2006年3月 | 仅在线 | 为 MATLAB 7.2（版本 2006a）修订 |
| 2006年9月 | 仅在线 | 为 MATLAB 7.3（版本 2006b）修订 |
| 2007年3月 | 仅在线 | 为 MATLAB 7.4（版本 2007a）修订并重命名 |
| 2007年9月 | 仅在线 | 为 MATLAB 7.5（版本 2007b）修订并重命名 |
| 2008年3月 | 仅在线 | 为 MATLAB 7.6（版本 2008a）修订并重命名 |
| 2008年10月 | 仅在线 | 为 MATLAB 7.7（版本 2008b）修订并重命名 |
| 2009年3月 | 仅在线 | 为 MATLAB 7.8（版本 2009a）修订 |
| 2009年9月 | 仅在线 | 为 MATLAB 7.9（版本 2009b）修订 |
| 2010年3月 | 仅在线 | 为 MATLAB 7.10（版本 2010a）修订并重命名 |
| 2010年9月 | 仅在线 | 为 MATLAB 7.11（版本 2010b）修订 |
| 2011年4月 | 仅在线 | 为 MATLAB 7.12（版本 2011a）修订 |
| 2011年9月 | 仅在线 | 为 MATLAB 7.13（版本 2011b）修订 |
| 2012年3月 | 仅在线 | 为 MATLAB 7.14（版本 2012a）修订 |
| 2012年9月 | 仅在线 | 为 MATLAB 8.0（版本 2012b）修订 |
| 2013年3月 | 仅在线 | 为 MATLAB 8.1（版本 2013a）修订 |
| 2013年9月 | 仅在线 | 为 MATLAB 8.2（版本 2013b）修订 |
| 2014年3月 | 仅在线 | 为 MATLAB 8.3（版本 2014a）修订 |
| 2014年10月 | 仅在线 | 为 MATLAB 8.4（版本 2014b）修订 |
| 2015年3月 | 仅在线 | 为 MATLAB 8.5（版本 2015a）修订 |
| 2015年9月 | 仅在线 | 为 MATLAB 8.6（版本 2015b）修订 |
| 2016年3月 | 仅在线 | 为 MATLAB 9.0（版本 2016a）修订 |
| 2016年9月 | 仅在线 | 为 MATLAB 9.1（版本 2016b）修订 |
| 2017年3月 | 仅在线 | 为 MATLAB 9.2（版本 2017a）修订 |
| 2017年9月 | 仅在线 | 为 MATLAB 9.3（版本 2017b）修订 |
| 2018年3月 | 仅在线 | 为 MATLAB 9.4（版本 2018a）修订 |
| 2018年9月 | 仅在线 | 为 MATLAB 9.5（版本 2018b）修订 |
| 2019年3月 | 仅在线 | 为 MATLAB 9.6（版本 2019a）修订 |
| 2019年9月 | 仅在线 | 为 MATLAB 9.7（版本 2019b）修订 |
| 2020年3月 | 仅在线 | 为 MATLAB 9.8（版本 2020a）修订 |
| 2020年9月 | 仅在线 | 为 MATLAB 9.9（版本 2020b）修订 |
| 2021年3月 | 仅在线 | 为 MATLAB 9.10（版本 2021a）修订 |
| 2021年9月 | 仅在线 | 为 MATLAB 9.11（版本 2021b）修订 |
| 2022年3月 | 仅在线 | 为 MATLAB 9.12（版本 2022a）修订 |
| 2022年9月 | 仅在线 | 为 MATLAB 9.13（版本 2022b）修订 |
| 2023年3月 | 仅在线 | 为 MATLAB 9.14（版本 2023a）修订 |

# 目录

## 1 API 参考

# API 参考

### MathWorks.MATLAB.Engine.MATLABEngine

将 MATLAB 用作计算引擎的 .NET 类

#### 描述

MATLABEngine 类使用一个 MATLAB 进程作为 .NET 应用程序的计算引擎。您可以将 MATLAB 函数作为 MATLABEngine 对象的方法进行调用，因为这些函数在调用时会被动态调用。您也可以调用您定义的函数和脚本。您可以向与 MATLABEngine 对象关联的 MATLAB 工作区发送数据并从中检索数据。

使用 MATLABEngine 类来启动新的 MATLAB 会话或连接到现有会话。

有关异常的信息，请参见“MathWorks.MATLAB.Exceptions .NET 异常类”。

#### 类详细信息

命名空间：MathWorks.MATLAB.Engine
超类：System.Dynamic.DynamicObject
接口：System.IDisposable

#### 不支持的启动选项

引擎不支持以下 MATLAB 启动选项：

- -h
- -help
- -?
- -n
- -e
- -softwareopengl
- -logfile

有关 MATLAB 启动选项的信息，请参见“常用启动选项”。

#### 方法摘要

##### 静态方法

- 第 1-3 页的“StartMATLAB” 同步启动 MATLAB。
- 第 1-4 页的“StartMATLABAsync” 异步启动 MATLAB。
- 第 1-5 页的“ConnectMATLAB” 同步连接到共享 MATLAB 会话。
- 第 1-7 页的“ConnectMATLABAsync” 异步连接到共享 MATLAB 会话。
- 第 1-7 页的“FindMATLAB” 同步查找共享 MATLAB 会话。
- 第 1-8 页的“FindMATLABAsync” 异步查找共享 MATLAB 会话。
- 第 1-9 页的“Dispose” 隐式调用以释放 using 语句创建的资源。
- 第 1-9 页的“TerminateEngineClient” 在运行时释放所有 MATLAB 资源。

##### 成员变量

- Workspace 访问 MATLAB 基础工作区。不支持访问全局工作区。

#### 特定运算符和函数

当分配给 dynamic 类型的变量时，您可以将任何 MATLAB 函数作为 MATLABEngine 对象的方法进行调用。当您调用函数时，引擎会动态调用 MATLAB 函数。有关详细信息，请参见第 1-10 页的“调用 MATLAB 函数”。

#### 方法详细信息

##### StartMATLAB

```
static MATLABEngine StartMATLAB();
static MATLABEngine StartMATLAB(string option);
static MATLABEngine StartMATLAB(string option1, ..., string optionN);
static MATLABEngine StartMATLAB(string[] options);
```

#### 描述

在单独的进程中使用可选的 MATLAB 启动选项同步启动 MATLAB 并连接到它。

#### 参数

| string option, string[] options | 用于启动 MATLAB 引擎的启动选项。您可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-2 页“不支持的启动选项”中列出的选项除外。有关选项列表，请参见特定平台的命令 matlab (Windows)、matlab (macOS) 或 matlab (Linux)。 |
|---|---|

#### 返回值

连接到共享 MATLAB 会话的 MATLABEngine 实例

## 1 API 参考

###### 抛出异常

| 异常 | 描述 |
|---|---|
| MathWorks.MATLAB.Exceptions.MATLABNotAvailableException | MATLAB 启动失败。 |
| System.ArgumentNullException | 空字符串不是有效参数。 |

##### C# 示例

使用一个启动选项启动新的 MATLAB 进程。完整的代码示例，请参阅“使用 -nosplash 选项启动 MATLAB”。

```csharp
using (dynamic eng = MATLABEngine.StartMATLAB("-nosplash"))
{
    eng.disp(new RunOptions(nargout: 0), "MATLAB started.");
}
```

##### VB.NET 示例

使用默认选项启动新的 MATLAB 进程。

```vb
Option Strict Off
Using matlab As Object = MATLABEngine.StartMATLAB()
    matlab.disp(New RunOptions(nargout:=0), "Hello, world.")
End Using
```

##### StartMATLABAsync

```csharp
static Task<MATLABEngine> StartMATLABAsync();

static Task<MATLABEngine> StartMATLABAsync(string option);

static Task<MATLABEngine> StartMATLABAsync(string option1, ..., string optionN);

static Task<MATLABEngine> StartMATLABAsync(string[] options,
System.Threading.CancellationToken token);
```

#### 描述

在单独的进程中异步启动 MATLAB，并可选择指定 MATLAB 启动选项，然后连接到该进程。

#### 参数

| 参数 | 描述 |
|---|---|
| string option, string[] options | 用于启动 MATLAB 引擎的启动选项。您可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但“不支持的启动选项”（第 1-2 页）中列出的选项除外。有关选项列表，请参阅特定平台的命令 matlab (Windows)、matlab (macOS) 或 matlab (Linux)。 |
| CancellationToken token | 用于取消异步任务的取消令牌。默认值为 System.Threading.CancellationToken.None。 |

#### 返回值

当 MATLABEngine 对象被实例化并连接到 MATLAB、收到取消请求或发生异常时完成的 Task。

###### 抛出异常

| 异常 | 描述 |
|---|---|
| MathWorks.MATLAB.Exceptions.MATLABNotAvailableException | MATLAB 启动失败。 |
| System.OperationCanceledException | 收到来自 System.Threading.CancellationToken 的取消请求。 |
| System.ArgumentNullException | 空字符串不是有效参数。 |

##### C# 示例

在后台启动两个 MATLAB 会话，然后等待两者都启动后再继续。完整的代码示例，请参阅“异步启动两个 MATLAB 会话”。

```csharp
try
{
    Task<MATLABEngine> startMatlab1 = MATLABEngine.StartMATLABAsync();
    Task<MATLABEngine> startMatlab2 = MATLABEngine.StartMATLABAsync();

    Console.WriteLine("Two MATLAB sessions are starting in the background.");
    Console.WriteLine("Wait for both to start before continuing.");
    await Task.WhenAll(startMatlab1, startMatlab2);
    Console.WriteLine("Two MATLAB sessions started.");
}
catch (MATLABNotAvailableException)
{
    Console.WriteLine("Could not start or connect to MATLAB engine.");
}
```

异步启动 MATLAB，但如果操作耗时超过 10 秒则取消。

```csharp
// Create a cancel token source, and set it to cancel after 10 seconds
CancellationTokenSource src = new CancellationTokenSource();
src.CancelAfter(TimeSpan.FromSeconds(10));
try {
    // Wait for the task to complete
    dynamic matlab = await MATLABEngine.StartMATLABAsync(src.Token);
    Console.WriteLine("MATLAB has started.");

} catch (MATLABNotAvailableException) {
    // Could not connect to MATLAB
    Console.Error.WriteLine("Could not start or connect to MATLAB engine.");
} catch (OperationCanceledException) {
    // Task was canceled before MATLAB started
    Console.Error.WriteLine("Task was canceled before completion.");
} finally {
    src.Dispose();
}
```

##### ConnectMATLAB

```csharp
static MATLABEngine ConnectMATLAB();

static MATLABEngine ConnectMATLAB(string name);
```

#### 描述

同步连接到本地计算机上的共享 MATLAB 会话，如果不存在则启动新会话。

- 如果您指定了共享 MATLAB 会话的名称，但引擎找不到具有该名称的会话，则引擎会抛出 MathWorks.MATLAB.Exceptions.MATLABNotAvailableException。
- 如果您未指定名称且没有可用的共享 MATLAB 会话，引擎将使用默认选项启动一个新的共享 MATLAB 会话。
- 如果您未指定名称且有可用的共享 MATLAB 会话，引擎将连接到第一个可用的会话。

#### 参数

| 参数 | 描述 |
|---|---|
| string name | 共享 MATLAB 会话的名称。使用 FindMATLAB 获取共享 MATLAB 会话的名称。 |

#### 返回值

MATLABEngine 的实例。

###### 抛出异常

| 异常 | 描述 |
|---|---|
| MathWorks.MATLAB.Exceptions.MATLABNotAvailableException | MATLAB 启动或连接失败。 |
| System.ArgumentNullException | 空字符串不是有效参数。 |

##### C# 示例

连接到找到的第一个共享 MATLAB 会话或启动一个新会话。

```csharp
using (dynamic matlab = MATLABEngine.ConnectMATLAB()) {
    matlab.disp(new RunOptions(nargout: 0), "Hello, shared MATLAB.");
}
```

按名称连接到共享 MATLAB 会话。

```csharp
using (dynamic matlab = MATLABEngine.ConnectMATLAB("MATLAB_1234")) {
    matlab.disp(new RunOptions(nargout: 0), "Hello, MATLAB_1234.");
}
```

有关在无法定位或连接到 MATLAB_1234 时显示消息的示例，请参阅“MathWorks.MATLAB.Exceptions.MATLABNotAvailableException”。

##### VB.NET 示例

连接到找到的第一个共享 MATLAB 会话或启动一个新会话。

```vb
Using matlab As Object = MATLABEngine.ConnectMATLAB()
    matlab.disp(New RunOptions(nargout: 0), "Hello, shared MATLAB.")
End Using
```

按名称连接到共享 MATLAB 会话。

```vb
Option Strict Off
Using matlab As Object = MATLABEngine.ConnectMATLAB("MATLAB_1234")
    matlab.disp(New RunOptions(nargout:=0), "Hello, MATLAB_1234.")
End Using
```

有关在无法定位或连接到 MATLAB_1234 时显示消息的示例，请参阅“MathWorks.MATLAB.Exceptions.MATLABNotAvailableException”。

##### ConnectMATLABAsync

```csharp
static Task<MATLABEngine> ConnectMATLABAsync();

static Task<MATLABEngine> ConnectMATLABAsync(string name);

static Task<MATLABEngine>
ConnectMATLABAsync(System.Threading.CancellationToken token);

static Task<MATLABEngine> ConnectMATLABAsync(string name,
System.Threading.CancellationToken token);
```

#### 描述

异步连接到本地计算机上的共享 MATLAB 会话，如果不存在则启动新会话。

- 如果您指定了共享 MATLAB 会话的名称，但引擎找不到具有该名称的会话，则引擎会抛出 MathWorks.MATLAB.Exceptions.MATLABNotAvailableException。
- 如果您未指定名称且没有可用的共享 MATLAB 会话，引擎将使用默认选项启动一个新的共享 MATLAB 会话。
- 如果您未指定名称且有可用的共享 MATLAB 会话，引擎将连接到第一个可用的会话。

#### 参数

| 参数 | 描述 |
|---|---|
| string name | 共享 MATLAB 会话的名称。使用 FindMATLABAsync 获取共享 MATLAB 会话的名称。 |
| CancellationToken token | 用于取消异步任务的取消令牌。默认值为 System.Threading.CancellationToken.None。 |

#### 返回值

当 MATLABEngine 对象被实例化并连接到 MATLAB、收到取消请求或发生异常时完成的 Task。

###### 抛出异常

| 异常 | 描述 |
|---|---|
| MathWorks.MATLAB.Exceptions.MATLABNotAvailableException | MATLAB 启动或连接失败。 |
| System.OperationCanceledException | 收到来自 System.Threading.CancellationToken 的取消请求。 |
| System.ArgumentNullException | 空字符串不是有效参数。 |

##### FindMATLAB

```csharp
static string[] FindMATLAB();
```

#### 描述

同步查找本地计算机上的所有共享 MATLAB 会话。

#### 参数

无。

#### 返回值

本地计算机上所有共享 MATLAB 会话名称的数组，如果没有可用会话则返回空数组。

##### C# 示例

连接到特定的 MATLAB 会话。

```csharp
// Find shared MATLAB sessions
string[] names = MATLABEngine.FindMATLAB();
if (names.Length == 0)
    Console.Error.WriteLine("No shared MATLAB sessions found.");
string myMATLAB = names[0]; // Pick the first
using (dynamic matlab = MATLABEngine.ConnectMATLAB(myMATLAB)) {
    matlab.disp(new RunOptions(nargout: 0), "Hello, shared MATLAB.");
}
```

##### VB.NET 示例

连接到特定的 MATLAB 会话。

```vb
Option Strict Off
'Find shared MATLAB sessions
Dim names As String() = MATLABEngine.FindMATLAB()
If names.Length = 0 Then
    Console.Error.WriteLine("No shared MATLAB sessions found.")
End If
Dim myMATLAB = names(0) 'Pick the first
Using matlab As Object = MATLABEngine.ConnectMATLAB(myMATLAB)
    matlab.disp(New RunOptions(nargout:=0), "Hello, shared MATLAB.")
End Using
```

##### FindMATLABAsync

```csharp
static Task<string[]> FindMATLABAsync();

static Task<string[]> FindMATLABAsync(System.Threading.CancellationToken token);
```

#### 描述

异步查找并返回本地计算机上所有共享 MATLAB 会话的名称。

#### 参数

| 参数 | 描述 |
|---|---|
| CancellationToken token | 用于取消异步任务的取消令牌。默认值为 System.Threading.CancellationToken.None。 |

#### 返回值

完成时包含本地计算机上所有共享 MATLAB 会话名称数组的 Task。

#### 异常

| System.OperationCanceledException | 收到来自 System.Threading.CancellationToken 的取消请求。 |

##### C# 示例

连接到找到的第一个共享 MATLAB 会话。

```csharp
static async void Main(string[] args) {
    string[] names = await MATLABEngine.FindMATLABAsync();
    if (names.Length == 0)
        Console.WriteLine("No MATLAB sessions available.");
    else
    {
        dynamic matlab = await MATLABEngine.ConnectMATLABAsync(names[0]);
        matlab.disp(new RunOptions(nargout: 0), "Hello, shared MATLAB.");
    }
}
```

#### Dispose

```csharp
static void Dispose();
```

#### 描述

隐式调用以释放 `using` 语句创建的资源。

##### C# 示例

```csharp
// 包装在 using 块中以确保正确释放非托管资源。
using (dynamic eng = MATLABEngine.StartMATLAB()) {
    eng.disp(new RunOptions(nargout: 0), "Hello, world.");
} // 当 "eng" 超出作用域时，会隐式调用 MATLABEngine.Dispose()。
```

##### VB.NET 示例

```vbnet
Option Strict Off
'包装在 using 块中以确保正确释放非托管资源。
Using eng As Object = MATLABEngine.StartMATLAB()
    eng.disp(New RunOptions(nargout:=0), "Hello, world.")
End Using
'当 "eng" 超出作用域时，会隐式调用 MATLABEngine.Dispose()。
```

#### TerminateEngineClient

```csharp
static void TerminateEngineClient();
```

#### 描述

在运行时释放所有 MATLAB 资源。

##### C# 示例

```csharp
using (dynamic matlab = MATLABEngine.StartMATLAB()) {
    matlab.disp(new RunOptions(nargout: 0), "Hello, world.");
}
MATLABEngine.TerminateEngineClient();
```

##### VB.NET 示例

```vbnet
Option Strict Off
Using matlab As Object = MATLABEngine.StartMATLAB()
    matlab.disp(New RunOptions(nargout:=0), "Hello, world.")
End Using
MATLABEngine.TerminateEngineClient();
```

#### 调用 MATLAB 函数

```csharp
ret = MATLABEngine.matlabfunc(dynamic arg1, ..., dynamic argN);
ret = MATLABEngine.matlabfunc(RunOptions options, __);
ret = MATLABEngine.matlabfunc(__, Name: Value);
ret = MATLABEngine.matlabfunc(__, "Name", Value);
```

#### 描述

调用 MATLAB 函数 `matlabfunc`。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `dynamic arg1, ..., dynamic argN` | 使用默认执行选项的 MATLAB 函数参数。使用 `dynamic` 类型在运行时解析必需的、位置的、命名的和可选参数的类型。MATLAB 函数决定 `arg1, ..., argN` 的类型。 |
| `RunOptions options` | 函数的执行选项，指定为 `MathWorks.MATLAB.Types.RunOptions` 对象。在函数参数之前指定执行选项。 |
| `Name and Value` | 参数对，指定为以下格式之一：<br>- `Name: Value`<br>- `"Name", Value`<br>其中 `Name` 是参数名称，`Value` 是对应的值。在任何先前语法的所有参数之后指定名称-值参数。 |

#### 返回值

MATLAB 函数的输出。对于同步调用的函数，返回值为：

- 对于 MATLAB 命令，返回 `null`
- 对于具有单个输出的函数，返回函数的输出
- 对于具有多个输出的函数，返回包装每个输出的 `ValueTuple`

对于异步调用的函数，返回值是一个 `Task`，该任务在 MATLAB 函数完成、发生异常或任务被取消时完成。`Task.Result` 属性包含函数的输出。

#### 异常

| 异常 | 描述 |
|---|---|
| `MathWorks.MATLAB.Exceptions.MATLABNotAvailableException` | 与 MATLAB 的连接丢失。 |
| `MathWorks.MATLAB.Exceptions.MATLABExecutionException` | 发生 MATLAB 运行时错误。 |
| `MathWorks.MATLAB.Exceptions.UnsupportedTypeException` | 无法将 MATLAB 函数的参数转换为原生 MATLAB 类型。 |
| `System.InvalidCastException` | 无法将 MATLAB 函数的返回值转换为给定的 .NET 类型。 |
| `System.OperationCanceledException` | 收到来自 System.Threading.CancellationToken 的取消请求。 |

##### C# 示例

在引擎对象 `matlab` 上调用 MATLAB `linspace` 函数。完整的代码示例，请参阅“从 .NET 传递变量到 MATLAB”。

```csharp
double[] A = matlab.linspace(-5.0,5.0);
```

#### 版本历史

在 R2022b 中引入

#### 另请参阅

“MathWorks.MATLAB.Exceptions .NET 异常类”

### MathWorks.MATLAB.Types.MATLABArray

表示 MATLAB 数组指针的 .NET 类

#### 描述

#### 类详细信息

命名空间：MathWorks.MATLAB.Types
基类：System.Dynamic.DynamicObject

#### 版本历史

在 R2022b 中引入

### MathWorks.MATLAB.Types.MATLABObject

表示 MATLAB 类标量实例的 .NET 类

#### 描述

用于在 .NET 应用程序中表示 MATLAB 类标量实例的动态类。使用此对象处理没有等效 .NET 类型的 MATLAB 类，例如 MATLAB classdef 类型。

#### 类详细信息

命名空间：MathWorks.MATLAB.Types
基类：System.Dynamic.DynamicObject

#### 方法

##### 公共方法

dynamic functionName(arg) 使用支持的参数列表 arg 调用 MATLAB functionName。

##### 成员变量

dynamic propName 使用点或句点属性说明符获取或设置对象属性 propName。

#### 异常

| MATLABExecutionException | 将无效的异构数组传递给 MATLAB。 |

#### 版本历史

在 R2022b 中引入

### MathWorks.MATLAB.Types.MATLABStruct

表示标量 MATLAB 结构体的 .NET 类

#### 描述

`MathWorks.MATLAB.Types.MATLABStruct` 类型表示 MATLAB 结构体类型。该对象的行为类似于只读字典。

#### 类详细信息

命名空间：MathWorks.MATLAB.Types
基类：System.Collections.Generic.IReadOnlyDictionary

#### 创建

`MATLABStruct(params(string,object)[] args)` 从键值对列表创建 `MATLABStruct` 的实例。`args` 应采用键、值的形式。字符串必须是有效的 MATLAB 标识符。

#### 方法

##### 公共方法

| 方法 | 描述 |
|---|---|
| `bool IsField(String field)` | 确定结构体是否包含此字段。 |
| `dynamic GetField(String field)` | 与字段关联的值。 |
| `dynamic x = s.[propertyName];` | 与属性名 `propertyName` 关联的值。通过点表示法调用。 |
| `override bool Equals(object o)` | 比较指定对象与 `MATLABStruct` 是否相等。相等性基于引用而非值定义。 |
| `override int GetHashCode()` | 此 `MATLABStruct` 的哈希码值。 |
| `int Count` | 结构体中的键值对数量。 |
| `System.Collections.Generic.IEnumerable<String> GetFieldNames` | 结构体中的字段。 |

#### 示例

##### 为 MATLAB 函数参数创建 MATLABStruct

在 C# 中创建 MATLABStruct 并分配键和值。

```csharp
using Mathworks.MATLAB.Types;
using Mathworks.MATLAB.Engine;

namespace CircleExample{
    class Main{

        public static void Creation(dynamic eng){
            //创建
            MATLABStruct circle1 = new MATLABStruct(("r",3),("piVal",3));

            //需求中图三所示的代码
            eng.getCircleArea(circle1);
        }

        public static void FunctionCall(dynamic eng){
            //调用返回 MATLAB 结构体的函数
            double radius= 5;

            //需求中图四所示的代码
            MATLABStruct circle2 = eng.circleInfo(radius);
        }

        public static void Main(string[] args){
            dynamic eng = MATLABEngine.StartMATLAB();
            eng.Dispose();
        }
    }
}
```

#### 异常

| FieldNotFoundException | 结构体中未定义该字段。 |
| UnsupportedTypeException | 当期望匿名类型时，传递了非匿名类型的对象。 |
| ArgumentException | 字段名不是有效的 MATLAB 标识符。 |

#### 版本历史

在 R2023a 中引入

#### 另请参阅

主题
“在 .NET 中使用 MATLAB 结构体”

### MathWorks.MATLAB.Types.MATLABWorkspace

管理与 MATLAB 基础工作区变量交互的 .NET 类

#### 描述

#### 类详细信息

命名空间：MathWorks.MATLAB.Types
基类：IReadOnlyDictionary

#### 方法摘要

##### 公共方法

dynamic this["varname"] 获取或设置工作区中的变量 *varname*。
int Count 获取工作区中的变量数量。
System.Collections.Generic.IEnumerable<string> Keys 获取工作区变量的名称，指定为可枚举集合。
System.Collections.Generic.IEnumerable<dynamic> Values 获取工作区变量的值，指定为可枚举集合。
bool ContainsKey(string key) 确定工作区是否包含指定的变量。
bool TryGetValue(string key, out dynamic value) 确定指定的键是否存在并获取其值。

#### 异常

| System.Collections.Generic.KeyNotFoundException | 指定了 MATLAB 基础工作区中不存在的变量。 |
| System.ArgumentNullException | 空字符串不是有效的参数。 |

#### 版本历史

在 R2022b 中引入

### MathWorks.MATLAB.Types.RunOptions

用于指定 MATLAB 函数评估选项的 .NET 类

#### 描述

使用 .NET RunOptions 对象在从 .NET 调用 MATLAB 函数时传递执行参数。这些选项指定了是否同步运行、输出流重定向位置以及如何返回参数。

#### 类详情

命名空间：MathWorks.MATLAB.Types

#### 创建

RunOptions(output, error, nargout, async, cancelToken); 创建一个 RunOptions 实例，其可选参数通过相应的属性名设置。

#### 属性

| 属性 | 描述 |
| :--- | :--- |
| Output | 输出流，指定为：<br>• null—使用默认值 Console.Out。<br>• TextWriter.Null—忽略标准输出。<br>• TextWriter—将输出存储在 TextWriter 对象中。<br>默认值为 Console.Out。 |
| Error | 错误流，指定为：<br>• null—使用默认值 Console.Error。<br>• TextWriter.Null—忽略错误消息。<br>• TextWriter—将错误存储在 TextWriter 对象中。<br>默认值为 Console.Error。 |
| Nargout | 输出参数的数量，指定为 int。默认值为 1。 |
| Async | 是否异步评估，指定为 true 或 false。默认值为 false。 |
| CancelToken | 用于异步评估的取消令牌，指定为 CancellationToken。默认值为 CancellationToken.None。 |

#### 版本历史

在 R2022b 中引入

### matlab::data::ArrayDimensions

指定数组维度的类型

#### 描述

使用 `ArrayDimensions` 类型来指定数组的大小。`ArrayDimensions` 指定为：

```
using ArrayDimensions = std::vector<size_t>;
```

#### 自由函数

**getNumElements**

```
inline size_t getNumElements(const ArrayDimensions& dims)
```

**描述**

根据 `ArrayDimensions` 确定元素数量。

**参数**

```
const ArrayDimensions& dims 数组维度。
```

**返回值**

```
inline size_t 元素数量。
```

**抛出异常**

无

#### 版本历史

**在 R2017b 中引入**

#### 另请参阅

**主题**

“MATLAB 数据 API 类型”

### matlab::data::ArrayFactory

用于创建数组的 C++ 类

#### 描述

使用 ArrayFactory 创建 matlab::data::Array 对象。

#### 类详情

命名空间：matlab::data
包含头文件：ArrayFactory.hpp

#### 构造函数

##### 默认构造函数

```
ArrayFactory()
```

###### 抛出异常

```
matlab::data::FailedToLoadLibMatlabDataArrayException 未加载具体实现。
```

##### 析构函数

```
~ArrayFactory()
```

##### 成员函数

- 第 1-19 页的 "createArray"
- 第 1-21 页的 "createScalar"
- 第 1-21 页的 "createCellArray"
- 第 1-22 页的 "createCharArray"
- 第 1-23 页的 "createStructArray"
- 第 1-24 页的 "createEnumArray"
- 第 1-25 页的 "createSparseArray"
- 第 1-26 页的 "createEmptyArray"
- 第 1-26 页的 "createBuffer"
- 第 1-26 页的 "createArrayFromBuffer"

##### createArray

```
template <typename T>
TypedArray<T> createArray(ArrayDimensions dims)

template <typename ItType, typename T>
TypedArray<T> createArray(ArrayDimensions dims,
    ItType begin,
    ItType end,
    InputLayout inputLayout)
```

```
template <typename T>
TypedArray<T> createArray(ArrayDimensions dims,
    const T* const begin,
    const T* const end)
```

```
template <typename T>
TypedArray<T> createArray(ArrayDimensions dims,
    std::initializer_list<T> data)
```

#### 描述

创建具有给定维度的 TypedArray<T>。如果指定了数据，createArray 将用数据填充数组。默认情况下，数据按列优先顺序复制。要指定数据布局，请使用 inputLayout 参数。

#### 模板参数

- ItType - 迭代器类型，指定为 std::iterator。
- T - 元素类型，指定为以下 C++ 数据类型之一。

| bool | int8_t | int16_t | int32_t | int64_t | uint8_t |
|---|---|---|---|---|---|
| uint16_t | uint32_t | uint64_t | float | double | char16_t |
| matlab::data::String | std::complex<double> | std::complex<float> | std::complex<int8_t> | std::complex<uint8_t> | std::complex<int16_t> |
| std::complex<uint16_t> | std::complex<int32_t> | std::complex<uint32_t> | std::complex<int64_t> | std::complex<uint64_t> | matlab::data::MATLABString |

要创建 matlab::data::Object 元素类型的数组，请使用 TypedArray<T> createArray(ArrayDimensions dims, ItType begin, ItType end) 语法。

#### 参数

| ArrayDimensions dims | 数组的维度。 |
| ItType begin | 用户提供的数据的起始和结束位置。迭代器的 value_type 决定了数据类型。 |
| ItType end | |
| InputLayout inputLayout | 输入数据的布局。InputLayout 的值为 COLUMN_MAJOR 或 ROW_MAJOR。 |
| const T* const begin | 以 C 风格指针指定的用户提供的数据的起始和结束位置。此语法支持所有基本类型、复数类型和字符串类型。 |
| const T* const end | |
| std::initializer_list<T> | 包含数据的初始化列表。 |

###### 抛出异常

matlab::OutOfMemoryException 无法分配数组。
matlab::data::NumberOfElementsExceedsMaximumException 元素数量大于 size_t。
matlab::data::InvalidArrayTypeException matlab::data::ObjectArray 的输入类型与 TypedArray<T> 的类型不匹配。

##### createScalar

```
template <typename T>
TypedArray<T> createScalar(const T val)

TypedArray<String> createScalar(const String val)

TypedArray<String> createScalar(const std::string val)

ObjectArray createScalar(const Object& val);
```

#### 描述

创建一个具有给定值的标量 TypedArray<T>。此方法支持算术类型、复数类型和字符串类型。

#### 参数

| const T val | 要插入标量的值。 |
| const String val | 对于 std::string 参数，如果 val 是 7 位 ASCII 数据，则该方法将其转换为 UTF16。 |
| const std::string val | |
| const Object& val | |

###### 抛出异常

| matlab::OutOfMemoryException | 无法分配数组。 |
| matlab::data::NonAsciiCharInInputDataException | 输入是 std::string 且包含非 ASCII 字符。 |

#### 示例

```
#include "MatlabDataArray.hpp"

int main() {
    matlab::data::ArrayFactory factory;

    // 创建一个包含两个标量值的向量
    std::vector<matlab::data::Array> args({
        factory.createScalar<int16_t>(100),
        factory.createScalar<int16_t>(60)});
    return 0;
}
```

## 相关主题

“使用单个返回参数调用函数”

##### createCellArray

```
CellArray createCellArray(ArrayDimensions dims)
```

```
template <typename ...Targs>
CellArray createCellArray(ArrayDimensions dims, Targs... data)
```

#### 描述

使用指定的数据创建 CellArray。数据按列优先顺序排列。

#### 模板参数

| ...Targs | 可变参数模板，包含：
- 算术类型
- 复数类型
- matlab::data::String
- std::string
- matlab::data::Array |

#### 参数

| ArrayDimensions dims | 元胞数组的维度。 |
| Targs... data | 要插入元胞数组的元素，指定为基本复数类型、字符串或 Array。 |

###### 抛出异常

| matlab::OutOfMemoryException | 无法分配数组。 |
| matlab::data::NonAsciiCharInInputDataException | 输入是 std::string 且包含非 ASCII 字符。 |
| matlab::data::NumberOfElementsExceedsMaximumException | 元素数量大于 size_t。 |

#### 示例

```
#include "MatlabDataArray.hpp"

int main()
{
    using namespace matlab::data;
    ArrayFactory f;
    CellArray myArray = f.createCellArray({ 1,2 },
        f.createCharArray("MATLAB Cell Array"),
        f.createArray<double>({ 2,2 }, { 1.2, 2.2, 3.2, 4.2 }));

    return 0;
}
```

##### createCharArray

```
CharArray createCharArray(String str)

CharArray createCharArray(std::string str)
```

#### 描述

从指定的输入创建一个 1xn 的 CharArray，其中 n 是字符串长度。

#### 参数

| matlab::data::String str | 要填充到数组中的数据。 |
| std::string str | |

###### 抛出异常

| matlab::OutOfMemoryException | 无法分配数组。 |
| matlab::data::NonAsciiCharInInputDataException | 输入是 std::string 且包含非 ASCII 字符。 |

#### 示例

```
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    CharArray A = factory.createCharArray("This is a char array");
    return 0;
}
```

##### createStructArray

```
StructArray createStructArray(ArrayDimensions dims,
    std::vector<std::string> fieldNames)
```

#### 描述

使用给定的维度和字段名创建 StructArray。

#### 参数

| ArrayDimensions dims | 数组的维度。 |
| std::vector<std::string> fieldNames | 结构体字段名的向量。 |

###### 抛出异常

| matlab::OutOfMemoryException | 无法分配数组。 |
| matlab::data::DuplicateFieldNameInStructArrayException | 指定了重复的字段名。 |
| matlab::data::NumberOfElementsExceedsMaximumException | 元素数量大于 size_t。 |

#### 示例

```
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory f;

    // 创建等效于 MATLAB 结构体 s 的 StructArray：
    // s = struct('loc', {'east', 'west'}, 'data', {[1, 2, 3], [4., 5., 6., 7., 8.]})
    StructArray S = f.createStructArray({ 1, 2 }, { "loc", "data" });
    S[0]["loc"] = f.createCharArray("east");
    S[0]["data"] = f.createArray<uint8_t>({ 1, 3 }, { 1, 2, 3 });
    S[1]["loc"] = f.createCharArray("west");
```

## 1 API 参考

```
S[1]["data"] = f.createArray<double>({ 1, 5 }, { 4., 5., 6., 7., 8. });

// 访问由 MATLAB 语句定义的值：
// s(1).data
Reference<Array> val = S[0]["data"];

return 0;
}
```

##### createEnumArray

```
EnumArray createEnumArray(ArrayDimensions dims,
    std::string className,
    std::vector<std::string> enums)

EnumArray createEnumArray(ArrayDimensions dims,
    std::string className)
```

#### 描述

创建一个类型为 `className` 的 `EnumArray`，该类型是一个已定义的类。如果指定了枚举名称列表，该方法将使用该列表初始化数组。

#### 参数

| 参数 | 描述 |
|---|---|
| `ArrayDimensions dims` | 数组的维度。 |
| `std::string className` | 枚举数组的类名。 |
| `std::vector<std::string> enums` | 枚举名称列表。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::OutOfMemoryException` | 无法分配数组。 |
| `matlab::data::MustSpecifyClassNameException` | 未指定类名。 |
| `matlab::data::WrongNumberOfEnumsSuppliedException` | 提供的枚举数量错误。 |
| `matlab::data::NumberOfElementsExceedsMaximumException` | 元素数量大于 `size_t`。 |

#### 示例

为本类中定义的 `TextColor.Blue` 枚举参数创建一个 `matlab::data::EnumArray` 对象。

```
classdef TextColor
    enumeration
        Red
        Green
        Blue
    end
end
```

将值移入参数向量。

```
#include "MatlabDataArray.hpp"
#include <vector>

int main()
{
    using namespace matlab::data;
    ArrayFactory f;
    auto blue = f.createEnumArray({ 1,1 }, "TextColor", { "Blue" });

    // 创建参数向量
    std::vector<Array> args({ f.createCharArray("My text"), std::move(blue) });

    return 0;
}
```

更多示例，请参阅“从 C++ 向 MATLAB 传递枚举”。

##### createSparseArray

```
template <typename T>
SparseArray<T> createSparseArray(ArrayDimensions dims,
    size_t nnz,
    buffer_ptr_t<T> data,
    buffer_ptr_t<size_t> rows,
    buffer_ptr_t<size_t> cols)
```

#### 描述

创建一个具有 `rows` 行和 `cols` 列维度的 `SparseArray<T>`。稀疏数组只能有两个维度。该方法不会复制缓冲区，数组将接管内存的所有权。

#### 模板参数

| 参数 | 描述 |
|---|---|
| `T` | 元素类型，指定为 `double`、`bool` 或 `std::complex<double>`。 |

#### 参数

| 参数 | 描述 |
|---|---|
| `ArrayDimensions dims` | 数组的维度。 |
| `size_t nnz` | 非零元素的数量。 |
| `buffer_ptr_t<T> data` | 包含非零元素的缓冲区。 |
| `buffer_ptr_t<size_t> rows` | 包含每个元素行值的缓冲区。 |
| `buffer_ptr_t<size_t> cols` | 包含每个元素列值的缓冲区。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::OutOfMemoryException` | 无法分配数组。 |
| `matlab::data::InvalidDimensionsInSparseArrayException` | 指定了两个以上的维度。 |
| `matlab::data::NumberOfElementsExceedsMaximumException` | 元素数量大于 `size_t`。 |

#### 示例

```
#include "MatlabDataArray.hpp"

int main() {
    std::vector<double> data = { 3.5, 12.98, 21.76 };
    std::vector<size_t> rows = { 0,0,1 };
    std::vector<size_t> cols = { 0,4,8 };
    size_t nnz = 3;

    matlab::data::ArrayFactory factory;
    auto data_p = factory.createBuffer<double>(nnz);
    auto rows_p = factory.createBuffer<size_t>(nnz);
    auto cols_p = factory.createBuffer<size_t>(nnz);

    double* dataPtr = data_p.get();
    size_t* rowsPtr = rows_p.get();
    size_t* colsPtr = cols_p.get();
    std::for_each(data.begin(), data.end(), [&](const double& e) { *(dataPtr++) = e; });
    std::for_each(rows.begin(), rows.end(), [&](const size_t& e) { *(rowsPtr++) = e; });
    std::for_each(cols.begin(), cols.end(), [&](const size_t& e) { *(colsPtr++) = e; });

    matlab::data::SparseArray<double> arr =
        factory.createSparseArray<double>({ 2,9 }, nnz, std::move(data_p),
            std::move(rows_p), std::move(cols_p));
    return 0;
}
```

##### createEmptyArray

```
Array createEmptyArray()
```

#### 描述

创建一个不包含任何元素的空 `Array`。

#### 返回值

| 类型 | 描述 |
|---|---|
| `Array` | 空数组。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::OutOfMemoryException` | 无法分配数组。 |

##### createBuffer

```
template <typename T>
buffer_ptr_t<T> createBuffer(size_t numberOfElements)
```

#### 描述

创建一个未初始化的缓冲区，用于传递给 `createArrayFromBuffer` 方法。

#### 模板参数

| 参数 | 描述 |
|---|---|
| `T` | 基本类型。 |

#### 参数

| 参数 | 描述 |
|---|---|
| `size_t numberOfElements` | 元素数量，而非实际缓冲区大小。 |

#### 返回值

| 类型 | 描述 |
|---|---|
| `buffer_ptr_t<T>` | 包含缓冲区的 `unique_ptr`。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::OutOfMemoryException` | 无法分配数组。 |

##### createArrayFromBuffer

```
template <typename T>
TypedArray<T> createArrayFromBuffer(ArrayDimensions dims,
    buffer_ptr_t<T> buffer,
    MemoryLayout memoryLayout = MemoryLayout::COLUMN_MAJOR)
```

#### 描述

使用给定的缓冲区创建一个 `TypedArray<T>`。

#### 模板参数

| 参数 | 描述 |
|---|---|
| `T` | 基本类型。 |

#### 参数

| 参数 | 描述 |
|---|---|
| `ArrayDimensions dims` | 数组的维度。 |
| `buffer_ptr_t<T> buffer` | 包含数据的缓冲区。缓冲区不会被复制。`TypedArray<T>` 对象将接管缓冲区的所有权。 |
| `MemoryLayout memoryLayout` | 输入缓冲区和创建的数组的内存布局，指定为 `MemoryLayout::COLUMN_MAJOR` 或 `MemoryLayout::ROW_MAJOR`。默认布局为 `COLUMN_MAJOR`。在对使用 `createArrayFromBuffer` 创建的数组使用 `matlab::data::TypedIterator<T>` 时，`MemoryLayout` 会影响返回元素的顺序。此参数是可选的。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::OutOfMemoryException` | 无法分配数组。 |
| `matlab::data::InvalidArrayTy peException` | 缓冲区类型无效。 |
| `matlab::data::InvalidMemoryL ayoutException` | 无效的内存布局。 |
| `matlab::data::InvalidDimensi onsInRowMajorArrayException` | 维度无效。对于使用 MATLAB R2019a 和 R2019b 创建的数组，如果行主序数组不是二维的，则会发生此异常。 |
| `matlab::data::NumberOfElemen tsExceedsMaximumException` | 元素数量大于 `size_t`。 |

#### 版本历史

在 R2017b 中引入

### matlab::data::Reference<Array>

获取 Array 引用的 C++ 类

#### 描述

使用 `Reference<Array>` 类获取容器对象（如 MATLAB 结构体或元胞数组）中 `Array` 元素的引用。该类是所有引用数组的引用类型的基类，并提供基本的数组信息。`ArrayRef` 定义为：

```
using ArrayRef = Reference<Array>;
```

#### 类详情

命名空间：`matlab::data`
包含头文件：`ArrayReferenceExt.hpp`

##### 成员函数

- "getType" 在第 1-28 页
- "getDimensions" 在第 1-28 页
- "getNumberOfElements" 在第 1-29 页
- "isEmpty" 在第 1-29 页

##### getType

```
ArrayType getType() const
```

#### 返回值

| 类型 | 描述 |
|---|---|
| `ArrayType` | 数组的类型 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此 `Array` 无效，或其中一个索引超出范围。 |
| `matlab::data::InvalidArrayTypeException` | 无法识别的数组类型。 |

##### getDimensions

```
ArrayDimensions getDimensions() const
```

#### 返回值

| 类型 | 描述 |
|---|---|
| `ArrayDimensions` | 数组维度向量。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此 `Array` 无效，或其中一个索引超出范围。 |

##### getNumberOfElements

```
size_t getNumberOfElements() const
```

#### 返回值

| 类型 | 描述 |
|---|---|
| `size_t` | 数组中的元素数量。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此 `Array` 无效，或其中一个索引超出范围。 |

##### isEmpty

```
bool isEmpty() const
```

#### 返回值

| 类型 | 描述 |
|---|---|
| `bool` | 如果数组为空则返回 `true`，否则返回 `false`。 |

#### 异常

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此 `Array` 无效，或其中一个索引超出范围。 |

#### 自由函数

- "getReadOnlyElements" 在第 1-29 页
- "getWritableElements" 在第 1-30 页

##### getReadOnlyElements

```
template <typename T>
Range<TypedIterator, T const> getReadOnlyElements(const Reference<Array>& ref)
```

#### 描述

获取一个包含 `Array` 或 `Reference<Array>` 元素的范围。范围内的迭代器是常量的。

#### 参数

| 参数 | 描述 |
|---|---|
| `const Reference<Array>& ref` | `Reference<Array>`。 |

## 1 API 参考

返回值

| Range<TypedIterator, T const> | 包含输入 `Reference<Array>` 元素的起始和结束迭代器的范围。 |
| :--- | :--- |

抛出异常

| matlab::data::InvalidArrayTypeException | 数组不包含类型 T。 |
| :--- | :--- |

##### getWritableElements

```cpp
template <typename T>
Range<TypedIterator, T> getWritableElements(Reference<Array>& ref)
```

描述

获取一个包含数组或 `Reference<Array>` 元素的范围。范围内的迭代器是非 const 的。

参数

| Reference<Array>& ref | `Reference<Array>`。 |
| :--- | :--- |

返回值

| Range<TypedIterator, T> | 包含输入 `Reference<Array>` 元素的起始和结束迭代器的范围。 |
| :--- | :--- |

抛出异常

| matlab::data::InvalidArrayTypeException | 数组不包含类型 T。 |
| :--- | :--- |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

ArrayType

### matlab::data::ArrayType

C++ 数组类型枚举类

#### 描述

使用 `ArrayType` 对象来标识 MATLAB 数组的数据类型和其他属性。

#### 类详情

命名空间：matlab::data
包含头文件：ArrayType.hpp

#### 枚举

```cpp
enum class ArrayType {
    UNKNOWN,
    LOGICAL,
    CHAR,
    DOUBLE,
    SINGLE,
    INT8,
    UINT8,
    INT16,
    UINT16,
    INT32,
    UINT32,
    INT64,
    UINT64,
    COMPLEX_DOUBLE,
    COMPLEX_SINGLE,
    COMPLEX_INT8,
    COMPLEX_UINT8,
    COMPLEX_INT16,
    COMPLEX_UINT16,
    COMPLEX_INT32,
    COMPLEX_UINT32,
    COMPLEX_INT64,
    COMPLEX_UINT64,
    CELL,
    STRUCT,
    VALUE_OBJECT,
    HANDLE_OBJECT_REF,
    ENUM,
    SPARSE_LOGICAL,
    SPARSE_DOUBLE,
    SPARSE_COMPLEX_DOUBLE,
    MATLAB_STRING
};
```

#### C++ 数据类型转换

| MATLAB ArrayType 值 | C++ 类型 | 描述 |
| :--- | :--- | :--- |
| DOUBLE | double | 双精度（64位）浮点数 |
| SINGLE | float | 单精度（32位）浮点数 |
| INT8 | int8_t | 有符号 8 位整数 |
| UINT8 | uint8_t | 无符号 8 位整数 |
| INT16 | int16_t | 有符号 16 位整数 |
| UINT16 | uint16_t | 无符号 16 位整数 |
| INT32 | int32_t | 有符号 32 位整数 |
| UINT32 | uint32_t | 无符号 32 位整数 |
| INT64 | int64_t | 有符号 64 位整数 |
| UINT64 | uint64_t | 无符号 64 位整数 |
| CHAR | char16_t | 16 位字符 |
| LOGICAL | bool | 逻辑值 |
| COMPLEX_DOUBLE | std::complex<double> | 复数，双精度（64位）浮点数 |
| COMPLEX_SINGLE | std::complex<float> | 复数，单精度（32位）浮点数 |
| COMPLEX_INT8 | std::complex<int8_t> | 复数，有符号 8 位整数 |
| COMPLEX_UINT8 | std::complex<uint8_t> | 复数，无符号 8 位整数 |
| COMPLEX_INT16 | std::complex<int16_t> | 复数，有符号 16 位整数 |
| COMPLEX_UINT16 | std::complex<uint16_t> | 复数，无符号 16 位整数 |
| COMPLEX_INT32 | std::complex<int32_t> | 复数，有符号 32 位整数 |
| COMPLEX_UINT32 | std::complex<uint32_t> | 复数，无符号 32 位整数 |
| COMPLEX_INT64 | std::complex<int64_t> | 复数，有符号 64 位整数 |
| COMPLEX_UINT64 | std::complex<uint64_t> | 复数，无符号 64 位整数 |
| CELL | matlab::data::Array | 包含其他数组的数组 |
| STRUCT | matlab::data::Struct | 具有命名字段的数组，可包含不同类型和大小的数据 |
| VALUE_OBJECT | matlab::data::Object | MATLAB 值对象 |
| HANDLE_OBJECT_REF | matlab::data::Object | 对 MATLAB 中现有句柄对象的引用 |
| ENUM | matlab::data::Enumeration | 枚举值数组 |
| SPARSE_LOGICAL | bool | 逻辑值的稀疏数组 |
| SPARSE_DOUBLE | double | 双精度浮点数的稀疏数组 |
| SPARSE_COMPLEX_DOUBLE | std::complex<double> | 复数双精度浮点数的稀疏数组 |
| MATLAB_STRING | matlab::data::MATLABString | MATLAB 字符串 |

#### 示例

##### 测试 COMPLEX_DOUBLE 类型的数组

假设你有一个如下声明的数组。

```cpp
matlab::data::TypedArray<double> const argArray
```

为 `argArray` 设置值后，调用 `sqrt` 函数。

```cpp
matlab::data::Array const tresults = matlabPtr->feval(u"sqrt", argArray);
```

这些语句测试结果是否为 `COMPLEX_DOUBLE` 类型，然后设置数组类型。

```cpp
matlab::data::TypedArray<std::complex<double>> results = factory.createEmptyArray();
matlab::data::ArrayType type = tresults.getType();
if (type == matlab::data::ArrayType::COMPLEX_DOUBLE)
    results = (matlab::data::TypedArray<std::complex<double>>) tresults;
else
    std::cout << "ERROR: complex double array expected." << std::endl;
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::data::apply_visitor | matlab::data::apply_visitor_ref

#### 主题

- "处理输入和输出"
- "在类型化、元胞和结构数组中访问数据"

### matlab::data::CellArray

用于访问 MATLAB 元胞数组的 C++ 类

#### 描述

`CellArray` 是一个以 `Array` 作为元素类型的 `TypedArray`。使用 `CellArray` 对象来访问 MATLAB 元胞数组。要创建 `CellArray`，请在 `ArrayFactory` 类中调用 `createCellArray`。

`CellArray` 定义为：

```cpp
using CellArray = TypedArray<Array>;
```

#### 类详情

命名空间：`matlab::data`
包含头文件：`TypedArray.hpp`

#### 版本历史

在 R2017b 中引入

#### 另请参阅

createCellArray

### matlab::data::CharArray

用于访问 MATLAB 字符数组的 C++ 类

#### 描述

使用 `CharArray` 对象来处理 MATLAB 字符数组。要创建 `CharArray`，请在 `ArrayFactory` 类中调用 `createCharArray`。

#### 类详情

命名空间：matlab::data
基类：TypedArray<char16_t>
包含头文件：CharArray.hpp

#### 构造函数

- 第 1-35 页的 "复制构造函数"
- 第 1-36 页的 "复制赋值运算符"
- 第 1-36 页的 "移动构造函数"
- 第 1-37 页的 "移动赋值运算符"

##### 复制构造函数

```cpp
CharArray(const CharArray& rhs)

CharArray(const Array& rhs)
```

#### 描述

创建 `CharArray` 对象的共享数据副本。

#### 参数

| const CharArray& rhs | 要复制的值。 |
| :--- | :--- |
| const Array& rhs | 指定为 `ArrayType::CHAR` 对象的值。 |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入数组的类型不是 `ArrayType::CHAR`。 |
| :--- | :--- |

#### 示例

```cpp
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    CharArray A = factory.createCharArray("This is a char array");
    CharArray B(A);

    return 0;
}
```

**相关主题**

createCharArray

##### 复制赋值运算符

```cpp
CharArray& operator=(const CharArray& rhs)

CharArray& operator=(const Array& rhs)
```

**描述**

将共享数据副本赋值给 `CharArray` 对象。

**参数**

| const CharArray& rhs | 要复制的值。 |
| :--- | :--- |
| const Array& rhs | 指定为 `ArrayType::CHAR` 对象的值。 |

**返回值**

| CharArray& | 更新后的实例。 |
| :--- | :--- |

**抛出异常**

| matlab::data::InvalidArrayTypeException | 输入数组的类型不是 `ArrayType::CHAR`。 |
| :--- | :--- |

**示例**

```cpp
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    CharArray A = factory.createCharArray("This is a char array");
    CharArray C = factory.createCharArray("");

    // 数组 A 和 C 引用相同的数据。
    C = A;

    return 0;
}
```

##### 移动构造函数

```cpp
CharArray(CharArray&& rhs)

CharArray(Array&& rhs)
```

#### 描述

将 `CharArray` 对象的内容移动到新实例。

#### 参数

| CharArray&& rhs | 要移动的值。 |
| :--- | :--- |
| Array&& rhs | 指定为 `ArrayType::CHAR` 对象的值。 |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入数组的类型不是 `ArrayType::CHAR`。 |
| :--- | :--- |

#### 示例

```cpp
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    CharArray A = factory.createCharArray("This is a char array");

    // 移动构造函数 - 创建 B，从 A 复制数据。A 不再有效。
    CharArray B(std::move(A));

    return 0;
}
```

##### 移动赋值运算符

```cpp
CharArray& operator=(CharArray&& rhs)

CharArray& operator=(Array&& rhs)
```

#### 描述

将输入赋值给此 `CharArray` 对象。

#### 参数

| CharArray&& rhs | 要移动的值。 |
| :--- | :--- |
| Array&& rhs | 指定为 `ArrayType::CHAR` 对象的值。 |

#### 返回值

| CharArray& | 更新后的实例。 |
| :--- | :--- |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入数组的类型不是 `ArrayType::CHAR`。 |
| :--- | :--- |

#### 示例

```cpp
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    CharArray A = factory.createCharArray("This is a char array");
```

## 1 API 参考

```cpp
// 移动赋值 - 数据从 A 移动到 C。A 不再有效。
CharArray C = factory.createCharArray("");
C = std::move(A);

return 0;
}
```

##### 成员函数

-   第 1-38 页的 "toUTF16"
-   第 1-38 页的 "toAscii"

##### toUTF16

```cpp
String toUTF16() const
```

#### 返回值

| matlab::data::String | CharArray 的内容，以 matlab::data::String 形式返回。 |
| :--- | :--- |

#### 异常

无

##### toAscii

```cpp
std::string toAscii() const
```

#### 返回值

| std::string | CharArray 的内容，以 ASCII 字符串形式返回。 |
| :--- | :--- |

#### 异常

| matlab::data::NonAsciiCharInRequestedAsciiOutputException | 数据包含非 ASCII 字符。 |
| :--- | :--- |

#### 示例

```cpp
#include "MatlabDataArray.hpp"

int main()
{
    using namespace matlab::data;
    ArrayFactory f;
    auto arr = f.createCharArray("helloworld");
    std::string s = arr.toAscii();

    return 0;
}
```

### 相关主题

"在 MATLAB 中求值数学函数"

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::data::String | TypedArray | 第 1-22 页的 "createCharArray"

### matlab::data::Reference<CharArray>

用于获取 CharArray 引用的 C++ 类

#### 描述

CharArrayExt 类扩展了可用于 CharArray 引用的 API。

#### 类详情

命名空间：matlab::data
基类：Reference<Array>
头文件：TypedArrayRef.hpp

##### 成员函数

-   第 1-40 页的 "toUTF16"
-   第 1-40 页的 "toAscii"

##### toUTF16

```cpp
String toUTF16() const
```

#### 返回值

| matlab::data::String | CharArray 引用的内容，以 matlab::data::String 字符串形式返回。 |
| :--- | :--- |

#### 异常

无

##### toAscii

```cpp
std::string toAscii() const
```

#### 返回值

| std::string | CharArray 引用的内容，以 ASCII 字符串形式返回。 |
| :--- | :--- |

#### 异常

| matlab::data::NonAsciiCharInRequestedAsciiOutputException | 数据包含非 ASCII 字符。 |
| :--- | :--- |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

CharArray | Reference<TypedArray<T>>

### matlab::data::ColumnMajor

用于创建以列优先顺序迭代的迭代器和范围的 C++ 类

#### 描述

使用 ColumnMajor 类创建以列优先顺序访问数组元素的迭代器和范围。要确定数组的内存布局，请调用 getMemoryLayout。

#### 类详情

命名空间：matlab::data
头文件：ColumnMajorIterator.hpp

#### 迭代器

-   第 1-42 页的 "起始迭代器"
-   第 1-43 页的 "结束迭代器"

##### 起始迭代器

```cpp
template <typename T>
static ColumnMajorIterator<T> begin(Array& arr)

template <typename T>
static ColumnMajorIterator<T> begin(TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T> begin(Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T> begin(TypedArrayRef<T>& ref)

template <typename T>
static ColumnMajorIterator<T const> begin(const Array& arr)

template <typename T>
static ColumnMajorIterator<T const> begin(const TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T const> begin(const Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T const> begin(const TypedArrayRef<T>& ref)

template <typename T>
static ColumnMajorIterator<T const> cbegin(const TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T const> cbegin(const Array& arr)

template <typename T>
static ColumnMajorIterator<T const> cbegin(const Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T const> cbegin(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个指向输入数组起始位置的 ColumnMajorIterator。为了在从数组读取数据时获得最佳性能，请使用返回 ColumnMajorIterator<T const> 的函数。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `Array& arr` | 用于创建迭代器的数组。 |
| `TypedArray<T>& arr` | 用于创建迭代器的数组。 |
| `Reference<Array>& ref` | 用于创建迭代器的数组的引用。 |
| `TypedArrayRef<T>& ref` | 用于创建迭代器的数组的引用。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `ColumnMajorIterator<T>` | 指向数组起始位置的非 const 迭代器。 |
| `ColumnMajorIterator<T const>` | 指向数组起始位置的 const 迭代器。 |

#### 异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::TypeMismatchException` | 数组的元素与 `<T>` 不匹配。 |

##### 结束迭代器

```cpp
template <typename T>
static ColumnMajorIterator<T> end(Array& arr)

template <typename T>
static ColumnMajorIterator<T> end(TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T> end(Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T> end(TypedArrayRef<T>& ref)

template <typename T>
static ColumnMajorIterator<T const> end(const Array& arr)

template <typename T>
static ColumnMajorIterator<T const> end(const TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T const> end(const Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T const> end(const TypedArrayRef<T>& ref)

template <typename T>
static ColumnMajorIterator<T const> cend(const TypedArray<T>& arr)

template <typename T>
static ColumnMajorIterator<T const> cend(const Array& arr)

template <typename T>
static ColumnMajorIterator<T const> cend(const Reference<Array>& ref)

template <typename T>
static ColumnMajorIterator<T const> cend(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个指向输入数组末尾的 ColumnMajorIterator。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `Array& arr` | 用于创建迭代器的 const 或非 const 数组。 |
| `TypedArray<T>& arr` | 用于创建迭代器的 const 或非 const 数组。 |
| `Reference<Array>& ref` | 用于创建迭代器的数组的 const 或非 const 引用。 |
| `TypedArrayRef<T>& ref` | 用于创建迭代器的数组的 const 或非 const 引用。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `ColumnMajorIterator<T>` | 指向数组末尾的非 const 迭代器。 |
| `ColumnMajorIterator<T const>` | 指向数组末尾的 const 迭代器。 |

#### 异常

| matlab::data::TypeMismatchException | 数组的元素与 `<T>` 不匹配。 |
| :--- | :--- |

##### 成员函数

-   第 1-44 页的 "readOnlyElements"
-   第 1-45 页的 "writableElements"

##### readOnlyElements

```cpp
template <typename T>
static Range<ColumnMajorIterator<T const>> readOnlyElements(const Array& arr)

template <typename T>
static Range<ColumnMajorIterator<T const>> readOnlyElements(const TypedArray<T>& arr)

template <typename T>
static Range<ColumnMajorIterator<T const>> readOnlyElements(const Reference<Array>& ref)

template <typename T>
static Range<ColumnMajorIterator<T const>> readOnlyElements(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个包含 const 迭代器的 Range。用于在从数组读取数据时获得最佳性能。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const Array& arr` | 用于创建迭代器的输入数组。 |
| `const TypedArray<T>& arr` | 用于创建迭代器的输入数组。 |
| `const TypedArrayRef<T>& ref` | 用于创建迭代器的输入数组的引用。 |
| `const Reference<Array>& ref` | 用于创建迭代器的输入数组的引用。 |

#### 返回值

Range<ColumnMajorIterator<T const>> 包含指向输入数组起始和结束位置的 const ColumnMajorIterators 的 Range。

#### 异常

matlab::data::TypeMismatchException 数组的元素与 `<T>` 不匹配。

##### writableElements

```cpp
template <typename T>
static Range<ColumnMajorIterator<T>> writableElements(Array& arr)

template <typename T>
static Range<ColumnMajorIterator<T>> writableElements(TypedArray<T>& arr)

template <typename T>
static Range<ColumnMajorIterator<T>> writableElements(Reference<Array>& ref)

template <typename T>
static Range<ColumnMajorIterator<T>> writableElements(TypedArrayRef<T>& ref)
```

#### 描述

创建一个包含非 const 迭代器的 Range。为了在从数组读取数据时获得最佳性能，请使用返回 ColumnMajorIterator<T const> 的 readOnlyElements。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| Array& arr | 用于创建迭代器的数组。 |
| TypedArray<T>& arr | 用于创建迭代器的数组。 |
| Reference<Array>& ref | 用于创建迭代器的数组的引用。 |
| TypedArrayRef<T>& ref | 用于创建迭代器的数组的引用。 |

#### 返回值

Range<ColumnMajorIterator<T>> 包含指向输入数组起始和结束位置的非 const ColumnMajorIterators 的 Range。

#### 异常

matlab::data::TypeMismatchException 数组的元素与 `<T>` 不匹配。

#### 版本历史

在 R2022a 中引入

#### 另请参阅

matlab::data::ColumnMajorIterator<T> | matlab::data::Range<ItType,ElemType> | matlab::data::Array | matlab::data::TypedArray<T> | matlab::data::TypedIterator<T> | matlab::data::Reference<T> | matlab::data::Reference<TypedArray<T>>

### matlab::data::ColumnMajorIterator<T>

提供列主序随机访问迭代器的模板化C++类

#### 描述

ColumnMajorIterator按列主序遍历数组中的元素。更多信息请参阅“MATLAB数据API随机访问迭代器”。

#### 类详情

命名空间：matlab::data
包含头文件：ColumnMajorIterator.hpp

#### 模板参数

| T | 所引用元素的类型。 |

#### 模板实例化

```
double
float
int8_t
uint8_t
int16_t
uint16_t
int32_t
uint32_t
int64_t
uint64_t
char16_t
bool
std::complex<double>
std::complex<float>
std::complex<int8_t>
std::complex<uint8_t>
std::complex<int16_t>
std::complex<uint16_t>
std::complex<int32_t>
std::complex<uint32_t>
std::complex<int64_t>
std::complex<uint64_t>
matlab::data::Array
matlab::data::Struct
matlab::data::Enumeration
matlab::data::MATLABString
```

#### 构造函数

-   第1-47页的“拷贝构造函数”
-   第1-47页的“拷贝赋值运算符”
-   第1-47页的“移动构造函数”
-   第1-48页的“移动赋值运算符”

##### 拷贝构造函数

```
ColumnMajorIterator(const ColumnMajorIterator<T>& rhs)
```

#### 描述

创建ColumnMajorIterator对象的副本。

#### 参数

| const ColumnMajorIterator<T>& rhs | 要复制的值。 |

###### 抛出异常

无

##### 拷贝赋值运算符

```
ColumnMajorIterator<T>& operator=(const ColumnMajorIterator<T>& rhs)
```

#### 描述

为ColumnMajorIterator对象赋新值。

#### 参数

| const ColumnMajorIterator<T>& rhs | 要赋的值。 |

#### 返回值

| ColumnMajorIterator<T>& | 更新后的实例。 |

###### 抛出异常

无

##### 移动构造函数

```
ColumnMajorIterator(ColumnMajorIterator<T> &&rhs)
```

#### 描述

将`ColumnMajorIterator`对象的内容移动到新实例。

#### 参数

| ColumnMajorIterator<T>&& rhs | 要移动的值。 |

###### 抛出异常

无

##### 移动赋值运算符

```
ColumnMajorIterator<T>& operator=(ColumnMajorIterator<T>&& rhs)
```

#### 描述

将输入转移到此`ColumnMajorIterator`对象。

#### 参数

| ColumnMajorIterator<T>&& rhs | 要转移的值。 |

#### 返回值

| ColumnMajorIterator<T>& | 更新后的实例。 |

###### 抛出异常

无

#### 版本历史

在R2022a中引入

#### 另请参阅

`matlab::data::ColumnMajor`

### matlab::data::EnumArray

用于访问MATLAB枚举数组的C++类

#### 描述

使用EnumArray对象访问枚举数组。要创建EnumArray，请调用ArrayFactory类中的createEnumArray。

#### 类详情

命名空间：matlab::data
基类：TypedArray<Enumeration>
包含头文件：EnumArray.hpp

#### 构造函数

-   第1-49页的“拷贝构造函数”
-   第1-49页的“拷贝赋值运算符”
-   第1-50页的“移动构造函数”
-   第1-50页的“移动赋值运算符”

##### 拷贝构造函数

```
EnumArray(const EnumArray& rhs)
EnumArray(const Array& rhs)
```

#### 描述

创建EnumArray对象的共享数据副本。

#### 参数

| const EnumArray& rhs | 要复制的值。 |
| const Array& rhs | 指定为EnumArray对象的值。 |

###### 抛出异常

```
matlab::data::InvalidArrayTypeException 输入Array的类型不是ArrayType::ENUM。
```

##### 拷贝赋值运算符

```
EnumArray& operator=(const EnumArray& rhs)
EnumArray& operator=(const Array& rhs)
```

#### 描述

为EnumArray对象赋共享数据副本。

#### 参数

| const EnumArray& rhs | 要复制的值。 |
| const Array& rhs | 指定为ArrayType::ENUM对象的值。 |

#### 返回值

| EnumArray& | 更新后的实例。 |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入Array的类型不是ArrayType::ENUM。 |

##### 移动构造函数

```
EnumArray(EnumArray&& rhs)

EnumArray(Array&& rhs)
```

#### 描述

将EnumArray对象的内容移动到新实例。

#### 参数

| EnumArray&& rhs | 要移动的值。 |
| Array&& rhs | 指定为ArrayType::ENUM对象的值。 |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入Array的类型不是ArrayType::ENUM。 |

##### 移动赋值运算符

```
EnumArray& operator=(EnumArray&& rhs)

EnumArray& operator=(Array&& rhs)
```

#### 描述

将输入赋值给此EnumArray对象。

#### 参数

| EnumArray&& rhs | 要移动的值。 |
| Array&& rhs | 指定为ArrayType::ENUM对象的值。 |

#### 返回值

| EnumArray& | 更新后的实例。 |

###### 抛出异常

| matlab::data::InvalidArrayTypeException | 输入Array的类型不是ArrayType::ENUM。 |

##### 成员函数

##### getClassName

```
std::string getClassName() const
```

#### 描述

返回此EnumArray的类名。

#### 返回值

std::string 类名。

###### 抛出异常

无

#### 示例

###### 显示枚举值

定义一个枚举类：

```
classdef MyClass
    enumeration
        A
        B
        C
    end
end
```

为MyClass.C枚举参数定义一个matlab::data::EnumArray对象并显示其值。

```
#include "MatlabDataArray.hpp"
#include "MatlabEngine.hpp"
#include <iostream>

int main()
{
    using namespace matlab::data;
    ArrayFactory f;
    auto e = f.createEnumArray({ 1,1 }, "MyClass", { "C" });
    // 显示枚举值
    std::cout << "属性值: " << std::string(e[0]) << std::endl;
    return 0;
}
```

#### 版本历史

在R2017b中引入

#### 另请参阅

TypedArray | 第1-24页的“createEnumArray” | Enumeration

#### 主题

“从C++向MATLAB传递枚举”

### matlab::data::Reference<EnumArray>

获取EnumArray引用的C++类

#### 描述

EnumArrayExt类扩展了可用于EnumArray引用的API。

#### 类详情

| 命名空间： | matlab::data |
| 基类： | Reference<Array> |
| 包含头文件： | TypedArrayRef.hpp |

##### 成员函数

##### getClassName

```
std::string getClassName() const
```

#### 描述

返回此EnumArray对象引用的类名。

#### 返回值

| std::string | 类名。 |

###### 抛出异常

无

#### 版本历史

在R2017b中引入

#### 另请参阅

EnumArray | Reference<TypedArray<T>>

### matlab::data::Enumeration

MATLAB枚举数组的元素类型

#### 描述

Enumeration是EnumArray对象的元素类型。

#### 类详情

命名空间：matlab::data
包含头文件：Enumeration.hpp

#### 版本历史

在R2017b中引入

#### 另请参阅

EnumArray

#### 主题

“MATLAB数据API类型”

### matlab::Exception

异常的C++基类

#### 描述

所有MATLAB C++异常都可以被捕获为`matlab::Exception`。

#### 类详情

命名空间：matlab
包含头文件：Exception.hpp

#### 版本历史

在R2017b中引入

#### 另请参阅

#### 主题

“MATLAB数据API异常”

### matlab::data::ForwardIterator<T>

为StructArray字段名提供前向迭代器支持的模板化C++类

#### 描述

使用ForwardIterator对象访问StructArray中一系列字段名元素。

#### 类详情

命名空间：matlab::data
包含头文件：ForwardIterator.hpp

#### 模板参数

| T | matlab::data::MATLABFieldIdentifier |

#### 构造函数

-   第1-56页的“拷贝构造函数”
-   第1-56页的“拷贝赋值运算符”

##### 拷贝构造函数

```
ForwardIterator(const ForwardIterator<T>& rhs)
```

#### 描述

创建ForwardIterator<T>对象的共享数据副本。

#### 参数

| const ForwardIterator<T>& rhs | 要复制的对象。 |

#### 返回值

| ForwardIterator | 新实例。 |

###### 抛出异常

无

##### 拷贝赋值运算符

```
ForwardIterator<T>& operator=(const ForwardIterator<T>& rhs)
```

#### 描述

为ForwardIterator<T>对象赋共享数据副本。

#### 参数

| const ForwardIterator<T>& rhs | 要赋值的对象。 |

#### 返回值

| ForwardIterator<T> | 更新后的实例。 |

###### 抛出异常

无

#### 其他运算符

-   第1-57页的“operator++”
-   第1-57页的“operator--”
-   第1-58页的“operator=”
-   第1-58页的“operator!=”
-   第1-58页的“operator*”
-   第1-58页的“operator->”
-   第1-59页的“operator[]”

##### operator++

```
ForwardIterator<T>& operator++()
```

#### 描述

前置递增运算符。

#### 返回值

| ForwardIterator<T>& | 更新后值的引用。 |

###### 抛出异常

无

##### operator--

```
ForwardIterator<T> operator--(int)
```

#### 描述

后置递减运算符。

#### 返回值

| ForwardIterator<T> | 新对象。 |

###### 抛出异常

无

## 1 API 参考

##### operator=

```
bool operator==(const ForwardIterator<T>& rhs) const
```

**参数**

| 参数 | 描述 |
|---|---|
| `const ForwardIterator<T>& rhs` | 要比较的迭代器。 |

**返回值**

| 返回值 | 描述 |
|---|---|
| `bool` | 如果迭代器指向同一个元素，则返回 true。否则，返回 false。 |

**抛出异常**

无

##### operator!=

```
bool operator!=(const ForwardIterator<T>& rhs) const
```

**参数**

| 参数 | 描述 |
|---|---|
| `const ForwardIterator<T>& rhs` | 要比较的迭代器。 |

**返回值**

| 返回值 | 描述 |
|---|---|
| `bool` | 如果此迭代器指向不同的元素，则返回 true。否则，返回 false。 |

**抛出异常**

无

##### operator*

```
reference operator*() const
```

**返回值**

| 返回值 | 描述 |
|---|---|
| `reference` | 迭代器所指向元素的共享副本，具体指定为：• 对于算术类型为 T&。• 对于非算术类型为 Reference<T>。 |

**抛出异常**

无

##### operator->

```
pointer operator->()
```

**返回值**

| 返回值 | 描述 |
|---|---|
| `pointer` | 指向此迭代器所指向元素的指针，具体指定为：- 对于算术类型为 T*。- 对于非算术类型为 Reference<T>*。 |

**抛出异常**

无

##### operator[]

```
reference operator[](const size_t& rhs) const
```

**描述**

使用线性索引获取引用。

**返回值**

| 返回值 | 描述 |
|---|---|
| `reference` | 此迭代器所指向的元素，具体指定为 typename iterator::reference。 |

**抛出异常**

无

#### 版本历史

在 R2017b 中引入

#### 另请参阅

StructArray | MATLABFieldIdentifier

### matlab::data::MATLABFieldIdentifier

用于标识 MATLAB 结构体数组中字段名的 C++ 类

#### 描述

#### 类详情

命名空间：`matlab::data`
包含：`MATLABFieldIdentifier.hpp`

#### 构造函数

- 第 1-60 页的“默认构造函数”
- 第 1-60 页的“构造函数”
- 第 1-60 页的“析构函数”
- 第 1-61 页的“拷贝构造函数”
- 第 1-61 页的“拷贝赋值运算符”
- 第 1-61 页的“移动构造函数”
- 第 1-62 页的“移动赋值运算符”

##### 默认构造函数

```
MATLABFieldIdentifier()
```

**描述**

构造一个空的 MATLABFieldIdentifier。

**抛出异常**

无

#### 构造函数

```
MATLABFieldIdentifier(std::string str)
```

**描述**

从 std::string 构造一个 MATLABFieldIdentifier。

**参数**

| 参数 | 描述 |
|---|---|
| `std::string str` | 包含字段名的字符串。 |

##### 析构函数

```
~MATLABFieldIdentifier()
```

**描述**

销毁一个 MATLABFieldIdentifier。

**抛出异常**

无

##### 拷贝构造函数

```
MATLABFieldIdentifier(const MATLABFieldIdentifier& rhs)
```

**描述**

创建 MATLABFieldIdentifier 对象的共享数据副本。

**参数**

| 参数 | 描述 |
|---|---|
| `const MATLABFieldIdentifier& rhs` | 要复制的值。 |

**抛出异常**

无

##### 拷贝赋值运算符

```
MATLABFieldIdentifier& operator=(MATLABFieldIdentifier const& rhs)
```

**描述**

将共享数据副本赋值给 MATLABFieldIdentifier 对象。

**参数**

| 参数 | 描述 |
|---|---|
| `MATLABFieldIdentifier const& rhs` | 要移动的值。 |

**返回值**

| 返回值 | 描述 |
|---|---|
| `MATLABFieldIdentifier&` | 更新后的实例。 |

**抛出异常**

无

##### 移动构造函数

```
MATLABFieldIdentifier(MATLABFieldIdentifier&& rhs)
```

**描述**

将 MATLABFieldIdentifier 对象的内容移动到新实例。

**参数**

| 参数 | 描述 |
|---|---|
| `MATLABFieldIdentifier&& rhs` | 要移动的值。 |

**抛出异常**

无

##### 移动赋值运算符

```
MATLABFieldIdentifier& operator=(MATLABFieldIdentifier&& rhs)
```

**参数**

| 参数 | 描述 |
|---|---|
| `MATLABFieldIdentifier&& rhs` | 要移动的值。 |

**返回值**

| 返回值 | 描述 |
|---|---|
| `MATLABFieldIdentifier&` | 更新后的实例。 |

**抛出异常**

无

##### 析构函数

```
~MATLABFieldIdentifier()
```

**描述**

销毁一个 MATLABFieldIdentifier。

#### 其他运算符

```
operator std::string
```

```
operator std::string() const
```

**返回值**

| 返回值 | 描述 |
|---|---|
| `std::string` | MATLABFieldIdentifier 对象的字符串表示。 |

**抛出异常**

无

#### 自由函数

```
operator==
```

```
bool operator==(const MATLABFieldIdentifier& rhs) const
```

**描述**

检查两个 MATLABFieldIdentifier 对象是否相同。

**参数**

| 参数 | 描述 |
|---|---|
| `const MATLABFieldIdentifier& rhs` | 要比较的值。 |

**返回值**

| 返回值 | 描述 |
|---|---|
| `bool` | 如果对象相同，则返回 true。否则，返回 false。 |

**抛出异常**

无

#### 示例

##### 获取结构体内容

使用结构体字段名访问传递给 C++ MEX 函数或 C++ Engine 程序的 MATLAB 结构体中的数据。

这是一个传递给 MEX 函数的结构体。Date 字段包含结构体创建时的日期（由 datetime 函数返回）。Data 字段包含一个数值。

```
s = struct("Date",string(datetime("today")),"Data",100);
```

在 MEX 函数中，将输入存储为 StructArray。使用 getFieldNames 成员函数获取表示结构体字段名的 MATLABFieldIdentifier 元素范围。使用第二个元素从 Data 字段获取数值数据。将数值数据存储在元素类型为 double 的 TypedArray 中。

```
matlab::data::StructArray inStruct(inputs[0]);
matlab::data::Range<matlab::data::ForwardIterator, matlab::data::MATLABFieldIdentifier const>
    fields = inStruct.getFieldNames();
const matlab::data::TypedArray<double> data = inStruct[0][fields.begin()[1]];
double cppData = data[0];
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

StructArray | ForwardIterator | TypedArray<T>

#### 主题

- “在类型化、单元格和结构体数组中访问数据”
- “从 C++ 创建结构体数组”

### matlab::data::MATLABString

MATLAB 字符串数组的元素类型

#### 描述

使用 MATLABString 在 C++ 中表示 MATLAB 字符串数组。为了能够表示缺失的字符串数组元素，MATLABString 被定义为：

```
using MATLABString = optional<String>;
```

有关 MATLAB 中字符串数组的更多信息，请参阅“创建字符串数组”。

#### 类详情

命名空间：`matlab::data`
包含：`String.hpp`

#### 示例

##### 将字符串数组从 MATLAB 传递到 MEX 函数

在 MATLAB 中创建一个字符串数组并将其传递给 C++ MEX 函数：

```
str(1) = "";
str(2) = "Gemini";
str(3) = string(missing)
result = myMexFcn(str);
```

在 MEX 函数中，将输入赋值给类型为 matlab::data::MATLABString 的数组。

```
matlab::data::TypedArray<matlab::data::MATLABString> stringArray = inputs[0];
```

##### 将字符串数组从 MEX 函数传递到 MATLAB

在 MEX 函数中创建一个字符串数组，并将此数组作为输出传递给 MATLAB。该数组定义了文本元素、一个空字符串和一个缺失的字符串元素。

```
matlab::data::ArrayFactory factory;
outputs[0] = factory.createArray<MATLABString>({ 1,3 },
    { matlab::data::MATLABString(u""),
      matlab::data::MATLABString(u"Gemini"),
      matlab::data::MATLABString() });
```

返回给 MATLAB 的结果是一个字符串数组。

```
result =

1x3 string array

    ""    "Gemini"    <missing>
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::data::String | matlab::data::optional<T>

#### 主题

- “编写可从 MATLAB 调用的 C++ 函数（MEX 文件）”
- “从 C++ 调用 MATLAB”

### matlab::data::Reference<MATLABString>

用于获取 `StringArray` 元素引用的 C++ 类

#### 描述

当使用 `operator[]` 访问 `StringArray` 或解引用字符串数组迭代器时，会创建一个 `Reference<MATLABString>` 对象。

#### 类详情

命名空间：`matlab::data`
包含：`MATLABStringReferenceExt.hpp`

#### 类型转换

```
String()
operator String() const
```

**返回值**

| 类型 | 描述 |
|---|---|
| `matlab::data::String` | 转换为 String 的 MATLABString 数组元素。 |

**抛出异常**

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此数组无效，或者其中一个索引超出范围。 |
| `matlab::data::TooManyIndicesProvidedException` | 提供的索引过多。 |
| `std::runtime_error` | 数组元素没有值。 |

##### 成员函数

- 第 1-66 页的“bool”
- 第 1-67 页的“has_value”

##### bool

```
operator bool() const
```

**描述**

检查字符串是否包含值。

**返回值**

| 类型 | 描述 |
|---|---|
| `operator` | 如果字符串包含值，则为 True。 |

**抛出异常**

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此数组无效，或者其中一个索引超出范围。 |
| `matlab::data::TooManyIndicesProvidedException` | 提供的索引过多。 |

##### has_value

```
bool has_value() const
```

**描述**

检查字符串是否包含值。

**返回值**

| 类型 | 描述 |
|---|---|
| `bool` | 如果字符串包含值，则为 True。 |

**抛出异常**

| 异常 | 描述 |
|---|---|
| `matlab::data::NotEnoughIndicesProvidedException` | 提供的索引不足。 |
| `matlab::data::InvalidArrayIndexException` | 提供的索引对此数组无效，或者其中一个索引超出范围。 |
| `matlab::data::TooManyIndicesProvidedException` | 提供的索引过多。 |

#### 版本历史

在 R2017b 中引入

### matlab::data::Array

所有数组类型的 C++ 基类

#### 描述

使用 Array 对象表示一维和多维数组。Array 类提供了获取所有数组通用信息的方法，例如维度和类型。该类提供了创建深拷贝（克隆）和共享数据副本的方法，并支持写时复制语义。

要构造 Array 对象，请使用 ArrayFactory 方法。

#### 类详情

命名空间：matlab::data
头文件：MDArray.hpp

#### 构造函数

-   第 1-68 页的“默认构造函数”
-   第 1-68 页的“拷贝构造函数”
-   第 1-69 页的“拷贝赋值运算符”
-   第 1-69 页的“移动构造函数”
-   第 1-69 页的“移动赋值运算符”

##### 默认构造函数

```
Array()
```

###### 抛出异常

无

##### 拷贝构造函数

```
Array(const Array& rhs)
```

#### 描述

创建 Array 对象的共享数据副本。

#### 参数

| const Array& rhs | 要复制的值。 |

###### 抛出异常

无

##### 拷贝赋值运算符

```
Array& operator=(const Array& rhs)
```

#### 描述

将共享数据副本赋值给 Array 对象。

#### 参数

| const Array& rhs | 要复制的值。 |

#### 返回值

| Array& | 更新后的实例。 |

###### 抛出异常

无

##### 移动构造函数

```
Array(Array&& rhs)
```

#### 描述

将 Array 对象的内容移动到新实例。

#### 参数

| Array&& rhs | 要移动的值。 |

###### 抛出异常

无

##### 移动赋值运算符

```
Array& operator=(Array&& rhs)
```

#### 描述

将输入赋值给此 Array 对象。

#### 参数

| Array&& rhs | 要移动的值。 |

#### 返回值

| Array& | 更新后的实例。 |

###### 抛出异常

无

##### 析构函数

```
virtual ~Array()
```

#### 索引运算符

##### operator[]

```
ArrayElementRef<false> operator[](size_t idx)
ArrayElementRef<true> operator[](size_t idx) const
```

#### 描述

允许对 const 和非 const 数组使用 [] 索引。索引从 0 开始。

#### 参数

| size_t idx | 第一个数组索引 |

#### 返回值

| ArrayElementRef<false> | 包含指定索引的临时对象。返回值允许修改或检索数组的元素。 |
| ArrayElementRef<true> | 包含指定索引的临时对象。返回值允许检索数组的元素，但不允许修改。 |

###### 抛出异常

无

##### 成员函数

-   第 1-70 页的“getType”
-   第 1-71 页的“getMemoryLayout”
-   第 1-71 页的“getDimensions”
-   第 1-71 页的“getNumberOfElements”
-   第 1-71 页的“isEmpty”

##### getType

```
ArrayType getType() const
```

#### 返回值

| ArrayType | 数组类型。 |

###### 抛出异常

无

##### getMemoryLayout

```
MemoryLayout getMemoryLayout() const
```

#### 返回值

| MemoryLayout | 数组的内存布局，指定为 MemoryLayout::COLUMN_MAJOR 或 MemoryLayout::ROW_MAJOR。 |

###### 抛出异常

| matlab::data::FeatureNotSupportedException | 在 R2019a 之前创建的数组不支持不同的内存布局。内存布局始终是列优先。 |

##### getDimensions

```
ArrayDimensions getDimensions() const
```

#### 返回值

| ArrayDimensions | 数组中每个维度的向量。 |

###### 抛出异常

无

##### getNumberOfElements

```
size_t getNumberOfElements() const
```

#### 返回值

| size_t | 数组中的元素数量。 |

###### 抛出异常

无

##### isEmpty

```
bool isEmpty() const
```

#### 返回值

| bool | 如果数组为空则为 True。如果数组不为空则为 False。 |

###### 抛出异常

无

#### 自由函数

-   第 1-72 页的“getReadOnlyElements”
-   第 1-72 页的“getWritableElements”

##### getReadOnlyElements

```
template <typename T>
Range<TypedIterator, T const> getReadOnlyElements(const Array& arr)
```

**描述**

获取包含 Array 元素的范围。范围中包含的迭代器是 const 的。

**参数**

| const Array& arr | 数组 |

**返回值**

| Range<TypedIterator, T const> | 包含输入数组的 begin 和 end 迭代器的范围。 |

**抛出异常**

| matlab::data::InvalidArrayTypeException | 数组不包含类型 T。 |

##### getWritableElements

```
template <typename T>
Range<TypedIterator, T> getWritableElements(Array& arr)
```

**描述**

获取包含 Array 元素的范围。范围中包含的迭代器是非 const 的。

**参数**

| Array& arr | 数组 |

**返回值**

| Range<TypedIterator, T> | 包含输入数组的 begin 和 end 迭代器的范围。 |

**抛出异常**

| matlab::data::InvalidArrayTypeException | 数组不包含类型 T。 |

#### 版本历史

**在 R2017b 中引入**

**R2022a：添加了对 matlab::data::Array 行优先顺序迭代的支持**

您可以以行优先或列优先顺序创建和迭代 matlab::data::Array 的数据。

**R2020a：添加了对 N-D 行优先内存布局的支持**

您可以创建具有行优先内存布局的 *N*-*D* `matlab::data::Array` 对象。以前，`createArrayFromBuffer` 函数仅在 2-D 中创建行优先数组。要创建具有行优先内存布局的 `matlab::data::Array` 对象，请将 `createArrayFromBuffer` 参数 `memoryLayout` 设置为 `MemoryLayout::ROW_MAJOR`。要确定现有 `matlab::data::Array` 对象的内存布局，请调用 `getMemoryLayout`。

**R2019a：添加了对行优先内存布局的支持**

创建 `matlab::data::Array`，其数据内存布局指定为列优先（默认）或行优先。有关更多信息，请参阅 `createArrayFromBuffer` 中的 `memoryLayout` 参数。要确定现有 `matlab::data::Array` 的内存布局，请调用 `getMemoryLayout`。

**另请参阅**

`ArrayFactory`

### matlab::data::Object

MATLAB 对象数组的元素类型

#### 描述

Object 是 ObjectArray 的元素类型。

#### 类详情

命名空间：matlab::data
头文件：Object.hpp

#### 版本历史

在 R2017b 中引入

#### 另请参阅

ObjectArray

### matlab::data::ObjectArray

访问 MATLAB 对象数组的 C++ 类

#### 描述

使用 ObjectArray 对象访问 MATLAB 对象数组。要创建 ObjectArray，请使用以下语法调用 ArrayFactory 类中的 createArray：

```
template <typename ItType, typename T>
TypedArray<T> createArray(ArrayDimensions dims,
    ItType begin,
    ItType end)
```

要创建标量对象，请使用以下语法调用 createScalar：

```
ObjectArray createScalar(const Object& val);
```

ObjectArray 定义为：

```
using ObjectArray = TypedArray<Object>;
```

#### 类详情

命名空间：matlab::data
头文件：ObjectArray.hpp

您不能将 ObjectArray 的元素组合成异构数组。

如果定义 Object 的类重写了 subsref 或 subsasgn，则您无法访问 ObjectArray 的元素。

#### MEX 和 Engine 应用程序中的对象

C++ MEX 和 C++ Engine 应用程序可以获取和设置 MATLAB 对象上的属性值。有关如何在这些应用程序中访问 MATLAB 对象的信息，请参阅以下主题：

-   “MEX 函数中的 MATLAB 对象” - 针对 C++ MEX 应用程序
-   “获取 MATLAB 对象并访问属性” - 针对 C++ Engine 应用程序

#### 版本历史

在 R2017b 中引入

#### 另请参阅

Object | createArray | createScalar

### matlab::data::optional\<T\>

表示可选值的模板化 C++ 类

#### 描述

使用 optional 对象表示可能存在也可能不存在的值。

#### 类详情

命名空间：matlab::data
头文件：Optional.hpp

#### 模板参数

| T | 数组类型，指定为 matlab::data::String。 |

#### 构造函数

-   第 1-76 页的“默认构造函数”
-   第 1-76 页的“拷贝构造函数”
-   第 1-76 页的“拷贝赋值运算符”
-   第 1-77 页的“移动构造函数”
-   第 1-77 页的“移动赋值运算符”

##### 默认构造函数

```
optional()
```

##### 拷贝构造函数

```
optional(const optional& other)
```

#### 描述

创建共享数据副本。

#### 参数

| const optional& other | 要复制的值。 |

###### 抛出异常

无

##### 拷贝赋值运算符

```
optional<T>& operator=(const optional<T>& other)
```

#### 描述

赋值共享数据副本。

#### 参数

| const optional<T>& other | 要复制的值。 |

#### 返回值

| optional<T>& | 更新后的实例。 |

#### 异常

无

##### 移动构造函数

```
optional(optional&& other)

optional(T&& value)
```

#### 描述

将 optional 对象的内容移动到新实例。

#### 参数

| optional&& other | 要移动的值。 |
| T&& value | 要移动的 T 类型值。 |

#### 异常

无

##### 移动赋值运算符

```
optional<T>& operator=(optional<T>&& other)

optional<T>& operator=(T&& value)
```

#### 描述

将输入赋值给此实例。

#### 参数

| optional<T>&& other | 要移动的值。 |
| T&& value | |

#### 返回值

| optional<T>& | 更新后的实例。 |

#### 异常

无

#### 其他运算符

- 第 1-78 页的 "operator="
- 第 1-78 页的 "operator->"
- 第 1-78 页的 "operator*"
- 第 1-79 页的 "operator T"

##### operator=

```
optional<T>& operator=(nullopt_t)
optional<T>& operator=(const optional<T>& other)
optional<T>& operator=(optional<T>&& other)
optional<T>& operator=(T&& value)
optional<T>& operator=(const T& value)
```

#### 描述

赋值运算符。

#### 返回值

| optional<T>& | 更新后的实例。 |

#### 异常

无

##### operator->

```
const T* operator->() const
T* operator->()
```

#### 返回值

| const T* | 指向元素的指针。 |
| T* | |

#### 异常

| std::runtime_error | optional 对象不包含值。 |

##### operator*

```
const T& operator*() const
T& operator*()
```

#### 返回值

| const T& | 对元素的引用。 |
| T& | |

#### 异常

| std::runtime_error | optional 对象不包含值。 |

##### operator T

```
operator T() const
```

#### 描述

将 optional<T> 值转换为 T。

#### 返回值

| operator | optional<T> 中包含的值（如果存在）。 |

#### 异常

| std::runtime_error | 没有值。 |

##### 成员函数

- 第 1-79 页的 "bool"
- 第 1-79 页的 "has_value"
- 第 1-80 页的 "swap"
- 第 1-80 页的 "reset"

##### bool

```
explicit operator bool() const
```

#### 描述

检查对象是否包含值。

#### 返回值

| operator | 如果对象包含值，则为 True。 |

#### 异常

无

##### has_value

```
bool has_value() const
```

#### 描述

检查对象是否包含值。

#### 返回值

| bool | 如果对象包含值，则为 True。 |

#### 异常

无

##### swap

```
void swap(optional &other)
```

#### 描述

将此 optional 实例的值与参数中包含的值交换。

#### 参数

| optional &other | 要交换的值。 |

#### 异常

无

##### reset

```
void reset()
```

#### 描述

将 optional 值重置为缺失状态。

#### 异常

无

#### 版本历史

**在 R2017b 中引入**

### matlab::data::Range<ItType,ElemType>

提供基于范围操作支持的模板化 C++ 类

#### 描述

Range 对象封装了 begin 和 end 函数，以支持基于范围的操作。

#### 类详情

命名空间：matlab::data
包含：Range.hpp

#### 模板参数

| IteratorType | 迭代器类型 |
|---|---|
| ElementType | 元素类型 |

#### 构造函数

- 第 1-81 页的 "Constructor"
- 第 1-81 页的 "Move Constructors"
- 第 1-82 页的 "Move Assignment Operators"

#### 构造函数

```
Range(IteratorType<ElementType> begin, IteratorType<ElementType> end)
```

#### 描述

创建一个 Range 对象。

#### 参数

| IteratorType<ElementType> begin | 范围的第一个和最后一个元素。 |
|---|---|
| IteratorType<ElementType> end | |

#### 返回值

| Range | 新实例。 |

#### 异常

无

##### 移动构造函数

```
Range(Range&& rhs)
```

#### 描述

将 Range 对象的内容移动到新实例。

#### 参数

| Range&& rhs | 要移动的 Range。 |

#### 返回值

| Range | 新实例。 |

#### 异常

无

##### 移动赋值运算符

```
Range& operator=(Range&& rhs)
```

#### 描述

将输入赋值给此 Range 对象。

#### 参数

| Range&& rhs | 要移动的 Range。 |

#### 返回值

| Range& | 更新后的实例。 |

#### 异常

无

##### begin

```
IteratorType<ElementType>& begin()
```

#### 返回值

| IteratorType<ElementType>& | 范围中的第一个元素。 |

#### 异常

无

##### end

```
IteratorType<ElementType>& end()
```

#### 返回值

| IteratorType<ElementType>& | 范围的末尾。 |

#### 异常

无

#### 版本历史

**在 R2017b 中引入**

### matlab::data::Reference<T>

获取数组元素引用的模板化 C++ 类

#### 描述

Reference 对象是对数组元素的引用，无需进行复制。Reference 是：

- 不是共享副本
- 只要包含引用的数组有效，它就有效
- 不是线程安全的

#### 类详情

命名空间：matlab::data
包含：Reference.hpp

#### 模板参数

| T | 所引用元素的类型，指定为： |
|---|---|
| | - Array |
| | - Struct |
| | - Enumeration |
| | - MATLABString |
| | - 所有 std::complex 类型 |

#### 构造函数

- 第 1-84 页的 "Copy Constructor"
- 第 1-84 页的 "Copy Assignment Operators"
- 第 1-85 页的 "Move Assignment Operators"
- 第 1-85 页的 "Move Constructors"

##### 拷贝构造函数

```
Reference(const Reference<T>& rhs)
```

#### 参数

| const Reference<T>& rhs | 要复制的值。 |

##### 拷贝赋值运算符

```
Reference<T>& operator=(const Reference<T>& rhs)
```

#### 参数

| const Reference<T>& rhs | 要复制的值。 |

#### 返回值

| Reference<T>& | 更新后的实例。 |

##### 移动赋值运算符

```
Reference<T>& operator=(Reference<T>&& rhs)
```

#### 参数

| Reference<T>&& rhs | 要移动的值。 |

#### 返回值

| Reference<T>& | 更新后的实例。 |

#### 异常

无

##### 移动构造函数

```
Reference(Reference<T>&& rhs)
```

#### 描述

将 Reference 对象的内容移动到新实例。

#### 参数

| Reference<T>&& rhs | 要移动的值。 |

#### 异常

无

#### 其他运算符

- 第 1-85 页的 "operator="
- 第 1-86 页的 "operator<<"
- 第 1-86 页的 "operator T()"
- 第 1-86 页的 "operator std::string()"

##### operator=

```
Reference<T>& operator=(T rhs)
Reference<T>& operator=(std::string rhs)
Reference<T>& operator=(String rhs)
```

#### 参数

| T rhs | 要赋值的值。被索引的数组必须是非 const 的。 |
| std::string rhs | 要赋值的字符串。数组必须是非 const 的，并且允许赋值字符串。 |
| String rhs | 要赋值给 StringArray 的字符串。被索引的数组必须是非 const 的。 |

#### 返回值

| Reference<T>& | 更新后的实例。 |

#### 异常

无

##### operator<<

```
std::ostream& operator <<(std::ostream& os, Reference<T> const& rhs)
```

#### 参数

| std::ostream& os | |
| Reference<T> const& rhs | |

#### 返回值

| std::ostream& | |

##### operator T()

```
operator T() const
```

#### 描述

从数组转换为元素。

#### 返回值

| T | 数组元素的共享副本。 |

#### 异常

无

##### operator std::string()

```
operator std::string() const
```

#### 描述

将数组转换为 std::string，并创建 std::string 的副本。此运算符仅对可以转换为 std::string 的类型有效。

#### 返回值

| std::string | 字符串。 |

#### 异常

| matlab::data::NonAsciiCharInputDataException | 输入是 std::string 且包含非 ASCII 字符。 |
| std::runtime_error | MATLABString 缺失。 |

#### 自由函数

##### operator==

```
inline bool operator ==(Reference<MATLABString> const& lhs, std::string const& rhs)

inline bool operator ==(std::string const& lhs, Reference<MATLABString> const& rhs)

inline bool operator ==(Reference<MATLABString> const& lhs, String const& rhs)

inline bool operator ==(String const& lhs, Reference<MATLABString> const& rhs)

inline bool operator ==(Reference<MATLABString> const& lhs, MATLABString const& rhs)

inline bool operator ==(MATLABString const& lhs, Reference<MATLABString> const& rhs)

inline bool operator ==(Reference<MATLABString> const& lhs, Reference<MATLABString> const& rhs)

template<typename T> bool operator ==(Reference<T> const& lhs, T const& rhs)

template<typename T> bool operator ==(T const& lhs, Reference<T> const& rhs)

template<typename T> bool operator ==(Reference<T> const& lhs, Reference<T> const& rhs)
```

#### 参数

| Reference<MATLABString> const& lhs | std::string const& rhs | 要比较的值。 |
| std::string const& lhs | Reference<MATLABString> const& rhs | |
| Reference<MATLABString> const& lhs | String const& rhs | |
| String const& lhs | Reference<MATLABString> const& rhs | |

## 1 API 参考

| Reference<MATLABString> const& lhs | MATLABString const& rhs |
| MATLABString const& lhs | Reference<MATLABString> const& rhs |
| Reference<MATLABString> const& lhs | Reference<MATLABString> const& rhs |
| Reference<T> const& lhs | T const& rhs |
| T const& lhs | Reference<T> const& rhs |
| Reference<T> const& lhs | Reference<T> const& rhs |

**返回值**

| bool | 如果值相等则返回 true。 |

**抛出异常**

| std::runtime_error | 无法将参数与 MATLABString 进行比较。 |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

**主题**
“访问 C++ 数据数组容器元素”

### matlab::data::RowMajor

用于创建按行优先顺序迭代的迭代器和范围的 C++ 类

#### 描述

使用 RowMajor 类创建迭代器和范围，以按行优先顺序访问数组元素。要确定数组的内存布局，请调用 getMemoryLayout。

#### 类详情

命名空间：matlab::data
包含头文件：RowMajorIterator.hpp

#### 迭代器

- 第 1-89 页的“起始迭代器”
- 第 1-90 页的“结束迭代器”

##### 起始迭代器

```
template <typename T>
static RowMajorIterator<T> begin(Array& arr)

template <typename T>
static RowMajorIterator<T> begin(TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T> begin(Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T> begin(TypedArrayRef<T>& ref)

template <typename T>
static RowMajorIterator<T const> begin(const Array& arr)

template <typename T>
static RowMajorIterator<T const> begin(const TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T const> begin(const Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T const> begin(const TypedArrayRef<T>& ref)

template <typename T>
static RowMajorIterator<T const> cbegin(const TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T const> cbegin(const Array& arr)

template <typename T>
static RowMajorIterator<T const> cbegin(const Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T const> cbegin(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个指向输入数组起始位置的 RowMajorIterator。为了在从数组读取数据时获得最佳性能，请使用返回 RowMajorIterator<T const> 的函数。

#### 参数

| Array& arr | 用于创建迭代器的数组，指定为 const 或非 const。 |
| TypedArray<T>& arr | 用于创建迭代器的数组，指定为 const 或非 const。 |
| Reference<Array>& ref | 用于创建迭代器的数组的引用，指定为 const 或非 const。 |
| TypedArrayRef<T>& ref | 用于创建迭代器的数组的引用，指定为 const 或非 const。 |

#### 返回值

| RowMajorIterator<T> | 指向数组起始位置的非 const 迭代器。 |
| RowMajorIterator<T const> | 指向数组起始位置的 const 迭代器。 |

###### 抛出异常

| matlab::data::TypeMismatchException | 数组的元素与 <T> 不匹配。 |

##### 结束迭代器

```
template <typename T>
static RowMajorIterator<T> end(Array& arr)

template <typename T>
static RowMajorIterator<T> end(TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T> end(Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T> end(TypedArrayRef<T>& ref)

template <typename T>
static RowMajorIterator<T const> end(const Array& arr)

template <typename T>
static RowMajorIterator<T const> end(const TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T const> end(const Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T const> end(const TypedArrayRef<T>& ref)

template <typename T>
static RowMajorIterator<T const> cend(const TypedArray<T>& arr)

template <typename T>
static RowMajorIterator<T const> cend(const Array& arr)

template <typename T>
static RowMajorIterator<T const> cend(const Reference<Array>& ref)

template <typename T>
static RowMajorIterator<T const> cend(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个指向输入数组末尾的 RowMajorIterator。

#### 参数

| Array& arr | 用于创建迭代器的数组，指定为 const 或非 const。 |
| TypedArray<T>& arr | 用于创建迭代器的数组。 |
| Reference<Array>& ref | 用于创建迭代器的数组的引用，指定为 const 或非 const。 |
| TypedArrayRef<T>& ref | 用于创建迭代器的数组的引用，指定为 const 或非 const。 |

#### 返回值

| RowMajorIterator<T> | 指向数组末尾的非 const 迭代器。 |
| RowMajorIterator<T const> | 指向数组末尾的 const 迭代器。 |

###### 抛出异常

| matlab::data::TypeMismatchException | 数组的元素与 <T> 不匹配。 |

##### 成员函数

- 第 1-91 页的“readOnlyElements”
- 第 1-92 页的“writableElements”

##### readOnlyElements

```
template <typename T>
static Range<RowMajorIterator<T const>> readOnlyElements(const Array& arr)

template <typename T>
static Range<RowMajorIterator<T const>> readOnlyElements(const TypedArray<T>& arr)

template <typename T>
static Range<RowMajorIterator<T const>> readOnlyElements(const Reference<Array>& ref)

template <typename T>
static Range<RowMajorIterator<T const>> readOnlyElements(const TypedArrayRef<T>& ref)
```

#### 描述

创建一个包含 const 迭代器的 Range。在从数组读取数据时使用此函数以获得最佳性能。

#### 参数

| const Array& arr | 用于创建迭代器的输入数组。 |
| const TypedArray<T>& arr | 用于创建迭代器的输入数组。 |
| const Reference<Array>& ref | 用于创建迭代器的输入数组的引用。 |
| const TypedArrayRef<T>& ref | 用于创建迭代器的输入数组的引用。 |

#### 返回值

| Range<RowMajorIterator<T const>> | 包含指向输入数组起始和结束位置的 const RowMajorIterators 的 Range。 |

###### 抛出异常

| matlab::data::TypeMismatchException | 数组的元素与 <T> 不匹配。 |

##### writableElements

```
template <typename T>
static Range<RowMajorIterator<T>> writableElements(Array& arr)

template <typename T>
static Range<RowMajorIterator<T>> writableElements(TypedArray<T>& arr)

template <typename T>
static Range<RowMajorIterator<T>> writableElements(Reference<Array>& ref)

template <typename T>
static Range<RowMajorIterator<T>> writableElements(TypedArrayRef<T>& ref)
```

#### 描述

创建一个包含非 const 迭代器的 Range。为了在从数组读取数据时获得最佳性能，请使用返回 RowMajorIterator<T const> 的 readOnlyElements。

#### 参数

| Array& arr | 用于创建迭代器的数组。 |
| TypedArray<T>& arr | 用于创建迭代器的数组。 |
| Reference<Array>& ref | 用于创建迭代器的数组的引用。 |
| TypedArrayRef<T>& ref | 用于创建迭代器的数组的引用。 |

#### 返回值

| Range<RowMajorIterator<T>> | 包含指向输入数组起始和结束位置的非 const RowMajorIterators 的 Range。 |

###### 抛出异常

| matlab::data::TypeMismatchException | 数组的元素与 <T> 不匹配。 |

#### 版本历史

在 R2022a 中引入

#### 另请参阅

matlab::data::RowMajorIterator<T> | matlab::data::Range<ItType,ElemType> | matlab::data::Array | matlab::data::TypedArray<T> | matlab::data::TypedIterator<T> | matlab::data::Reference<T> | matlab::data::Reference<TypedArray<T>>

### matlab::data::RowMajorIterator<T>

用于提供行优先随机访问迭代器的模板化 C++ 类

#### 描述

RowMajorIterator 按行优先顺序遍历数组中的元素。有关更多信息，请参阅“MATLAB 数据 API 随机访问迭代器”。

#### 类详情

命名空间：matlab::data
包含头文件：RowMajorIterator.hpp

#### 模板参数

| T | 所引用元素的类型。 |

#### 模板实例化

```
double
float
int8_t
uint8_t
int16_t
uint16_t
int32_t
uint32_t
int64_t
uint64_t
char16_t
bool
std::complex<double>
std::complex<float>
std::complex<int8_t>
std::complex<uint8_t>
std::complex<int16_t>
std::complex<uint16_t>
std::complex<int32_t>
std::complex<uint32_t>
std::complex<int64_t>
std::complex<uint64_t>
```

#### 构造函数

-   第 1-95 页的“复制构造函数”
-   第 1-95 页的“复制赋值运算符”
-   第 1-95 页的“移动构造函数”
-   第 1-96 页的“移动赋值运算符”

##### 复制构造函数

```
RowMajorIterator(const RowMajorIterator<T>& rhs)
```

#### 描述

创建 `RowMajorIterator` 对象的副本。

#### 参数

| const RowMajorIterator<T>& rhs | 要复制的值。 |

#### 异常

无

##### 复制赋值运算符

```
RowMajorIterator<T>& operator=(const RowMajorIterator<T>& rhs)
```

#### 描述

为 `RowMajorIterator` 对象赋一个新值。

#### 参数

| const RowMajorIterator<T>& rhs | 要赋的值。 |

#### 返回值

| RowMajorIterator<T>& | 更新后的实例。 |

#### 异常

无

##### 移动构造函数

```
RowMajorIterator(RowMajorIterator<T> &&rhs)
```

#### 描述

将 `RowMajorIterator` 对象的内容移动到一个新实例。

#### 参数

`RowMajorIterator<T>&& rhs` 要移动的值。

#### 异常

无

##### 移动赋值运算符

```
RowMajorIterator<T>& operator=(RowMajorIterator<T>&& rhs)
```

#### 描述

将输入转移到此 `RowMajorIterator` 对象。

#### 参数

`RowMajorIterator<T>&& rhs` 要转移的值。

#### 返回值

`RowMajorIterator<T>&` 更新后的实例。

#### 异常

无

#### 版本历史

于 R2022a 中引入

#### 另请参阅

`matlab::data::RowMajor` | `matlab::data::TypedIterator<T>` | `matlab::data::ColumnMajorIterator<T>`

### matlab::data::SparseArray<T>

用于访问 MATLAB 稀疏数组数据的模板化 C++ 类

#### 描述

使用 `SparseArray` 对象处理稀疏 MATLAB 数组。要创建 `SparseArray`，请在 `ArrayFactory` 类中调用 `createSparseArray`。

#### 类详情

命名空间：`matlab::data`
基类：`matlab::data::Array`
包含：`SparseArray.hpp`

#### 模板参数

| T | 所引用元素的类型，指定为： |
|---|---|
| | • bool |
| | • double |
| | • std::complex<double> |

#### 构造函数

-   第 1-97 页的“复制构造函数”
-   第 1-98 页的“复制赋值运算符”
-   第 1-98 页的“移动构造函数”
-   第 1-99 页的“移动赋值运算符”

##### 复制构造函数

```
SparseArray(const SparseArray<T>& rhs)

SparseArray(const Array& rhs)
```

#### 描述

创建 `SparseArray` 对象的共享数据副本。

#### 参数

| const SparseArray<T>& rhs | 要复制的值。 |
| const Array& rhs | 指定为 `ArrayType::SPARSE_LOGICAL`、`ArrayType::SPARSE_DOUBLE` 或 `ArrayType::SPARSE_COMPLEX_DOUBLE` 类型的 Array 的值。 |

#### 异常

```
matlab::data::InvalidArrayTypeException 输入 Array 的类型不是稀疏类型。
```

##### 复制赋值运算符

```
SparseArray& operator=(const SparseArray<T>& rhs)
SparseArray& operator=(const Array& rhs)
```

#### 描述

为 `SparseArray` 对象赋一个共享数据副本。

#### 参数

| const SparseArray<T>& rhs | 要复制的值。 |
| const Array& rhs | 指定为 `ArrayType::SPARSE_LOGICAL`、`ArrayType::SPARSE_DOUBLE` 或 `ArrayType::SPARSE_COMPLEX_DOUBLE` 类型的 Array 的值。 |

#### 返回值

| SparseArray& | 更新后的实例。 |

#### 异常

```
matlab::data::InvalidArrayTypeException 输入 Array 的类型不是稀疏类型。
```

##### 移动构造函数

```
SparseArray(SparseArray&& rhs)
SparseArray(Array&& rhs)
```

#### 描述

将 `SparseArray` 对象的内容移动到一个新实例。

#### 参数

| const SparseArray<T>& rhs | 要移动的值。 |
| const Array& rhs | 指定为 `ArrayType::SPARSE_LOGICAL`、`ArrayType::SPARSE_DOUBLE` 或 `ArrayType::SPARSE_COMPLEX_DOUBLE` 类型的 Array 的值。 |

#### 异常

```
matlab::data::InvalidArrayTypeException 输入 Array 的类型不是稀疏类型。
```

##### 移动赋值运算符

```
SparseArray& operator=(SparseArray<T>&& rhs)
SparseArray& operator=(Array&& rhs)
```

#### 描述

将输入赋给此 `SparseArray` 对象。

#### 参数

| const SparseArray<T>& rhs | 要移动的值。 |
| const Array& rhs | 指定为 `ArrayType::SPARSE_LOGICAL`、`ArrayType::SPARSE_DOUBLE` 或 `ArrayType::SPARSE_COMPLEX_DOUBLE` 类型的 Array 的值。 |

#### 返回值

| SparseArray& | 更新后的实例。 |

#### 异常

| matlab::data::InvalidArrayTypeException | 输入 Array 的类型不是稀疏类型。 |

#### 迭代器

-   第 1-99 页的“起始迭代器”
-   第 1-99 页的“结束迭代器”

##### 起始迭代器

```
iterator begin()
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

| iterator | 指向数组起始位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

#### 异常

无

##### 结束迭代器

```
iterator end()
const_iterator end() const
const_iterator cend() const
```

#### 返回值

| iterator | 指向数组结束位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

#### 异常

无

##### 成员函数

-   第 1-100 页的“getNumberOfNonZeroElements”
-   第 1-100 页的“getIndex”

##### getNumberOfNonZeroElements

```
size_t getNumberOfNonZeroElements() const
```

#### 描述

返回数组中非零元素的数量。

#### 返回值

| size_t | 数组中非零元素的数量。 |

#### 异常

无

##### getIndex

```
SparseIndex getIndex(const TypedIterator<T>& it)
SparseIndex getIndex(const TypedIterator<T const>& it)
```

#### 描述

返回迭代器所指向的非零条目的行-列坐标。

#### 参数

| const TypedIterator<T>& it | 指向稀疏矩阵中当前条目的迭代器。 |
| const TypedIterator<T const>& it | |

#### 返回值

| SparseIndex | 迭代器所指向的非零条目的行-列坐标。`SparseIndex` 定义为 `std::pair<size_t, size_t>`。 |

#### 异常

无

#### 版本历史

于 R2017b 中引入

#### 另请参阅

Array | createSparseArray

### matlab::data::Reference<SparseArray<T>>

用于获取 SparseArray 引用的模板化 C++ 类

#### 描述

使用 `Reference<SparseArray>` 类获取容器对象（如 MATLAB 结构体或元胞数组）中 `SparseArray` 元素的引用。

#### 类详情

命名空间：matlab::data
包含：SparseArrayRef.hpp

#### 模板参数

| T | SparseArray 中元素的类型，指定为 `bool`、`double` 或 `std::complex<double>`。 |

#### 迭代器

-   第 1-102 页的“起始迭代器”
-   第 1-102 页的“结束迭代器”

##### 起始迭代器

```
iterator begin()
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

| iterator | 指向数组起始位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

#### 异常

无

##### 结束迭代器

```
iterator end()
const_iterator end() const
const_iterator cend() const
```

#### 返回值

| iterator | 指向数组起始位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

#### 异常

无

##### 成员函数

##### getNumberOfNonZeroElements

```
size_t getNumberOfNonZeroElements() const
```

#### 描述

返回数组中非零元素的数量。由于稀疏数组只存储非零元素，此方法返回的是实际数组大小。它与指定完整数组大小的数组维度不同。

#### 返回值

| size_t | 数组中非零元素的数量。 |

#### 异常

无

#### 版本历史

于 R2017b 中引入

### matlab::data::String

表示字符串的类型，定义为 `std::basic_string<char16_t>`

#### 描述

`String` 类定义了 `StringArray` 的元素类型。`String` 定义为：

```
using String = std::basic_string<char16_t>;
```

#### 类详情

命名空间：matlab::data
包含：String.hpp

#### 版本历史

于 R2017b 中引入

#### 另请参阅

matlab::data::MATLABString

### matlab::data::StringArray

用于访问 MATLAB 字符串数组的 C++ 类

#### 描述

使用 `StringArray` 对象访问 MATLAB 字符串数组。要创建 `StringArray`，请在 `ArrayFactory` 类中使用 `MATLABString` 模板调用 `createArray` 或 `createScalar`。

`StringArray` 定义为：

```
using StringArray = TypedArray<MATLABString>;
```

#### 类详情

命名空间：`matlab::data`
包含：`TypedArray.hpp`

#### 版本历史

于 R2017b 中引入

#### 另请参阅

MATLABString

### matlab::data::StructArray

用于访问 MATLAB 结构体数组的 C++ 类

#### 描述

使用 StructArray 对象来处理 MATLAB 结构体数组。要访问数组中单个元素的某个字段，请使用字段名。要创建 StructArray 对象，请调用 ArrayFactory 类中的 createStructArray。

#### 类详情

命名空间：matlab::data
基类：TypedArray<Struct>
头文件：StructArray.hpp

#### 构造函数

-   第 1-106 页的“拷贝构造函数”
-   第 1-106 页的“拷贝赋值运算符”
-   第 1-107 页的“移动构造函数”
-   第 1-107 页的“移动赋值运算符”

##### 拷贝构造函数

```
StructArray(const StructArray& rhs)
StructArray(const Array& rhs)
```

#### 描述

创建 StructArray 对象的共享数据副本。

#### 参数

| const StructArray& rhs | 要复制的值。 |
| const Array& rhs | 指定为 ArrayType::STRUCT 对象的值。 |

###### 抛出异常

```
matlab::data::InvalidArrayTypeException 输入数组的类型不是 ArrayType::STRUCT。
```

##### 拷贝赋值运算符

```
StructArray& operator=(const StructArray& rhs)
StructArray& operator=(const Array& rhs)
```

#### 描述

将共享数据副本赋值给 `StructArray` 对象。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const StructArray& rhs` | 要复制的值。 |
| `const Array& rhs` | 指定为 `ArrayType::STRUCT` 对象的值。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `StructArray&` | 更新后的实例。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入数组的类型不是 `ArrayType::STRUCT`。 |

##### 移动构造函数

```
StructArray(StructArray&& rhs)
StructArray(Array&& rhs)
```

#### 描述

将 `StructArray` 对象的内容移动到新实例。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `StructArray&& rhs` | 要移动的值。 |
| `Array&& rhs` | 指定为 `ArrayType::STRUCT` 对象的值。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入数组的类型不是 `ArrayType::STRUCT`。 |

##### 移动赋值运算符

```
StructArray& operator=(StructArray&& rhs)
```

#### 描述

将输入赋值给此 `StructArray` 对象。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `StructArray&& rhs` | 要移动的值。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `StructArray&` | 更新后的实例。 |

###### 抛出异常

无

##### 析构函数

```
~StructArray()
```

#### 描述

释放 StructArray 对象的内存。

##### 成员函数

-   第 1-108 页的“getFieldNames”
-   第 1-108 页的“getNumberOfFields”

##### getFieldNames

```
Range<ForwardIterator, MatlabFieldIdentifier const> getFieldNames() const
```

#### 返回值

| Range<ForwardIterator, MatlabFieldIdentifier const> | 包含 begin 和 end 迭代器，用于访问 StructArray 对象中的所有字段。 |

###### 抛出异常

无

##### getNumberOfFields

```
size_t getNumberOfFields() const
```

#### 返回值

| size_t | 字段数量。 |

###### 抛出异常

无

#### 示例

##### 创建 StructArray

假设你有以下 MATLAB 结构体。

```
s = struct('loc', {'east', 'west'}, 'data', {[1, 2, 3], [4., 5., 6., 7., 8.]})
```

创建一个包含 loc 为 east 的数据的变量。

```
val = s(1).data
```

以下 C++ 代码创建了这些变量。

```
#include "MatlabDataArray.hpp"

int main() {
    using namespace matlab::data;
    ArrayFactory factory;
    StructArray S = factory.createStructArray({ 1,2 }, { "loc", "data" });
    S[0]["loc"] = factory.createCharArray("east");
    S[0]["data"] = factory.createArray<uint8_t>({ 1, 3 }, { 1, 2, 3 });
    S[1]["loc"] = factory.createCharArray("west");
    S[1]["data"] = factory.createArray<double>({ 1, 5 }, { 4., 5., 6., 7., 8. });

    Reference<Array> val = S[0]["data"];
    return 0;
}
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

Range | createStructArray | MATLABFieldIdentifier | Struct

#### 主题

“创建结构体数组并发送到 MATLAB”

### matlab::data::Reference<StructArray>

获取 StructArray 引用的 C++ 类

#### 描述

StructArrayExt 类扩展了 StructArray 引用可用的 API。

#### 类详情

| 命名空间： | matlab::data |
| 基类： | Reference<Array> |
| 头文件： | TypedArrayRef.hpp |

##### 成员函数

-   第 1-110 页的“getFieldNames”
-   第 1-110 页的“getNumberOfFields”

##### getFieldNames

```
Range<ForwardIterator, MATLABFieldIdentifier const> getFieldNames() const
```

#### 返回值

| Range<ForwardIterator, MatlabFieldIdentifier const> | 包含 begin 和 end 方法，用于访问 StructArray 对象中的所有字段。 |

###### 抛出异常

无

##### getNumberOfFields

```
size_t getNumberOfFields() const
```

#### 返回值

| size_t | 字段数量。 |

###### 抛出异常

无

#### 版本历史

在 R2017b 中引入

#### 另请参阅

StructArray | Reference<TypedArray<T>>

### matlab::data::Struct

MATLAB 结构体数组的元素类型

#### 描述

Struct 是 StructArray 对象的元素类型。

#### 类详情

命名空间：matlab::data
头文件：Struct.hpp

#### 迭代器

-   第 1-111 页的“起始迭代器”
-   第 1-111 页的“结束迭代器”

##### 起始迭代器

```
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

const_iterator 指向数组起始位置的迭代器，指定为 TypedIterator<typename std::add_const<T>::type>

###### 抛出异常

无

##### 结束迭代器

```
const_iterator end() const
const_iterator cend() const
```

#### 返回值

const_iterator 指向数组结束位置的迭代器，指定为 TypedIterator<typename std::add_const<T>::type>

###### 抛出异常

无

#### 索引运算符

```
operator[]
```

```
Array operator[](std::string idx) const
```

**描述**

允许对 StructArray 对象使用 [] 索引。索引从 0 开始。

**参数**

| std::string idx | 字段名。 |

**返回值**

| Array | 在指定字段找到的数组的共享副本。 |

**抛出异常**

| matlab::data::InvalidFieldNameException | 此 StructArray 中不存在该字段。 |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

StructArray | 第 1-23 页的“createStructArray”

### matlab::data::Reference<Struct>

获取 StructArray 元素引用的 C++ 类

#### 描述

使用 Reference<Struct> 类访问 StructArray 的元素。

#### 类详情

命名空间：matlab::data
头文件：StructRef.hpp

#### 索引运算符

##### operator[]

```
Reference<Array> operator[](std::string idx)
Array operator[](std::string idx) const
```

#### 描述

使用字段名索引到 Struct 中。

#### 参数

| std::string idx | 字段名。 |

#### 返回值

| Reference<Array> | 对在指定字段找到的数组的引用。 |
| Array | 在指定字段找到的数组的共享副本。 |

###### 抛出异常

| matlab::data::InvalidFieldNameException | 结构体中不存在该字段。 |

#### 迭代器

-   第 1-113 页的“起始迭代器”
-   第 1-114 页的“结束迭代器”

##### 起始迭代器

```
iterator begin()
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

| iterator | 指向字段列表起始位置的迭代器，指定为 TypedIterator<T>。 |
| const_iterator | 迭代器，指定为 TypedIterator<typename std::add_const<T>::type>。 |

###### 抛出异常

无

##### 结束迭代器

```
iterator end()
const_iterator end() const
const_iterator cend() const
```

#### 返回值

| iterator | 指向字段列表结束位置的迭代器，指定为 TypedIterator<T>。 |
| const_iterator | 迭代器，指定为 TypedIterator<typename std::add_const<T>::type>。 |

###### 抛出异常

无

#### 类型转换

Struct()

```
operator Struct() const
```

#### 返回值

| Struct | Struct 的共享副本。 |

###### 抛出异常

无

#### 版本历史

在 R2017b 中引入

### matlab::data::TypedArray<T>

用于访问数组数据的模板化 C++ 类

#### 描述

模板化的 TypedArray 类提供类型安全的 API 来处理所有 MATLAB 数组类型（稀疏数组除外）。要创建 TypedArray，请调用 ArrayFactory 类中的 createArray 或 createScalar，并使用第 1-115 页“模板实例化”中列出的模板之一。

此类定义了以下迭代器类型：

```
using iterator = TypedIterator<T>;
using const_iterator = TypedIterator<T const>;
```

#### 类详情

命名空间：matlab::data
基类：matlab::data::Array
头文件：TypedArray.hpp

#### 模板参数

| T | 所引用元素的类型。 |

#### 模板实例化

```
double
float
int8_t
uint8_t
int16_t
uint16_t
int32_t
uint32_t
int64_t
uint64_t
char16_t
bool
std::complex<double>
std::complex<float>
std::complex<int8_t>
std::complex<uint8_t>
std::complex<int16_t>
```

## 1 API 参考

```
std::complex<uint16_t>
std::complex<int32_t>
std::complex<uint32_t>
std::complex<int64_t>
std::complex<uint64_t>
matlab::data::Array
matlab::data::Struct
matlab::data::Enumeration
matlab::data::MATLABString
```

#### 构造函数

-   第 1-116 页的“复制构造函数”
-   第 1-116 页的“复制赋值运算符”
-   第 1-117 页的“移动构造函数”
-   第 1-117 页的“移动赋值运算符”

##### 复制构造函数

```
TypedArray(const TypedArray<T>& rhs)
TypedArray(const Array& rhs)
```

#### 描述

创建输入的共享数据副本。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| const TypedArray<T>& rhs | 要复制的值。 |
| const Array& rhs | 指定为 `matlab::data::Array` 对象的值。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入 `Array` 的类型与 `TypedArray<T>` 的类型不匹配。 |

##### 复制赋值运算符

```
TypedArray<T>& operator=(const TypedArray<T>& rhs)
TypedArray<T>& operator=(const Array& rhs)
```

#### 描述

将输入的共享数据副本赋值给此 `TypedArray<T>`。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| const TypedArray<T>& rhs | 要复制的值。 |
| const Array& rhs | 指定为 `matlab::data::Array` 对象的值。 |

#### 返回值

`TypedArray<T>&` 更新后的实例。

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入 `Array` 的类型与 `TypedArray<T>` 的类型不匹配。 |

##### 移动构造函数

```
TypedArray(TypedArray<T>&& rhs)
TypedArray(Array&& rhs)
```

#### 描述

将输入的内容移动到新实例。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| TypedArray<T>&& rhs | 要移动的值。 |
| Array&& rhs | 指定为 `matlab::data::Array` 对象的值。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入类型不匹配。 |

##### 移动赋值运算符

```
TypedArray<T>& operator=(TypedArray<T>&& rhs)
TypedArray<T>& operator=(Array&& rhs)
```

#### 描述

将输入移动到此 `TypedArray<T>` 对象。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| TypedArray<T>&& rhs | 要移动的值。 |

#### 返回值

`TypedArray<T>&` 更新后的实例。

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | 输入 `Array` 的类型与 `TypedArray<T>` 的类型不匹配。 |

##### 析构函数

```
virtual ~TypedArray()
```

#### 迭代器

-   第 1-118 页的“起始迭代器”
-   第 1-118 页的“结束迭代器”

##### 起始迭代器

```
iterator begin()
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| iterator | 指向数组起始位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

###### 抛出异常

无

##### 结束迭代器

```
iterator end()
const_iterator end() const
const_iterator cend() const
```

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| iterator | 指向数组结束位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

###### 抛出异常

无

#### 索引运算符

##### operator[]

```
ArrayElementTypedRef<T, std::is_const<T>::value> operator[](size_t idx)
ArrayElementTypedRef<T, true> operator[](size_t idx) const
```

#### 描述

允许对 `TypedArray` 进行 `[]` 索引。索引从 0 开始。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| size_t idx | 第一个数组索引。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `ArrayElementTypedRef<T, std::is_const<T>::value>` | 包含指定索引的临时对象。如果类型 `T` 是 `const`，则返回值允许检索数组元素，但不能修改。否则，元素可以被修改或检索。 |
| `ArrayElementTypedRef<T, true>` | 包含指定索引的临时对象。返回值允许检索数组元素，但不能修改。 |

###### 抛出异常

无

##### 成员函数

##### release

```
buffer_ptr_t<T> release()
```

#### 描述

从 `Array` 释放底层缓冲区。如果 `Array` 是共享的，则会创建缓冲区的副本；否则，不会创建副本。缓冲区释放后，数组不包含任何元素。

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `buffer_ptr_t<T>` | 包含数据指针的 `unique_ptr`。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidArrayTypeException` | `TypedArray` 不支持释放缓冲区。 |

#### 示例

##### 为数组元素赋值

创建一个等同于 MATLAB 数组 `[1 2; 3 4]` 的数组，然后用单个值替换数组的每个元素。

```
#include "MatlabDataArray.hpp"

int main() {
    matlab::data::ArrayFactory factory;
    // 创建一个等同于 MATLAB 数组 [1 2; 3 4] 的数组。
    matlab::data::TypedArray<double> D = factory.createArray<double>({ 2,2 }, { 1,3,2,4 });
    // 更改值。
    for (auto& elem : D) {
        elem = 5.5;
    }
    return 0;
}
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

`Array` | `ArrayType`

#### 主题

“将 MATLAB 计算结果引入 C++”

### matlab::data::Reference<TypedArray<T>>

用于获取 `TypedArray` 引用的模板化 C++ 类

#### 描述

`Reference<TypedArray<T>>` 类扩展了 `Array` 引用可用的 API。它派生自 `Reference<Array>` 类，并提供迭代器和类型安全的索引。`Reference<TypedArray<T>>` 不是线程安全的——不要在线程之间传递 `TypedArray` 对象的引用。

`TypedArrayRef` 在 `TypedArrayRef.hpp` 中定义为：

```
template <typename T>
using TypedArrayRef = Reference<TypedArray<T>>;
```

#### 类详情

命名空间：`matlab::data`
基类：`Reference<Array>`
包含：`TypedArrayRef.hpp`

#### 构造函数

```
Reference(const Reference<Array>& rhs)
```

#### 描述

从 `Reference<Array>` 对象创建 `Reference<TypedArray<T>>` 对象。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| const Reference<Array>& rhs | 要复制的值。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::TypeMismatchException` | `Array` 的元素与 `<T>` 不匹配。 |

#### 迭代器

-   第 1-121 页的“起始迭代器”
-   第 1-122 页的“结束迭代器”

##### 起始迭代器

```
iterator begin()
const_iterator begin() const
const_iterator cbegin() const
```

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| iterator | 指向数组起始位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

###### 抛出异常

无

##### 结束迭代器

```
iterator end()
const_iterator end() const
const_iterator cend() const
```

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| iterator | 指向数组结束位置的迭代器，指定为 `TypedIterator<T>`。 |
| const_iterator | 迭代器，指定为 `TypedIterator<typename std::add_const<T>::type>`。 |

###### 抛出异常

无

#### 索引运算符

##### operator[]

```
ArrayElementTypedRef<arr_elem_type, std::is_const<T>::value> operator[](size_t idx)
ArrayElementTypedRef<arr_elem_type, true> operator[](size_t idx) const
```

#### 描述

允许对 `Array` 的引用进行 `[ ]` 索引。索引从 0 开始。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| size_t idx | 第一个数组索引。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `ArrayElementTypedRef<arr_elem_type, std::is_const<T>::value>` | 包含指定索引的临时对象。如果类型 `T` 是 `const`，则返回值允许检索数组元素，但不能修改。否则，元素可以被修改或检索。 |
| `ArrayElementTypedRef<arr_elem_type, true>` | 包含指定索引的临时对象。返回值允许检索数组元素，但不能修改。 |

###### 抛出异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::data::InvalidFieldNameException` | 字段名对于结构体无效。 |

#### 其他运算符

##### operator=

```
Reference<TypedArray<T>>& operator= (TypedArray<T> rhs)
```

#### 描述

将 `TypedArray` 赋值给被引用 `Array` 的一个元素。被索引的 `Array` 必须是非 `const` 的。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| TypedArray<T> rhs | 要赋值的值。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `Reference<TypedArray<T>>&` | 更新后的实例。 |

###### 抛出异常

无

#### 版本历史

在 R2017b 中引入

### matlab::data::TypedIterator<T>

用于提供内存顺序随机访问迭代器的模板化 C++ 类

#### 描述

`TypedIterator` 按元素在计算机内存中的顺序进行迭代，这可能是列优先或行优先。要确定数组的内存布局，请调用 `getMemoryLayout`。有关更多信息，请参阅“MATLAB Data API 随机访问迭代器”。

#### 类详情

命名空间：`matlab::data`
包含：`TypedIterator.hpp`

#### 模板参数

| 参数 | 描述 |
| :--- | :--- |
| T | 所引用元素的类型。 |

#### 模板实例化

```
double
float
int8_t
uint8_t
int16_t
uint16_t
int32_t
uint32_t
int64_t
uint64_t
char16_t
bool
std::complex<double>
std::complex<float>
std::complex<int8_t>
std::complex<uint8_t>
std::complex<int16_t>
std::complex<uint16_t>
std::complex<int32_t>
std::complex<uint32_t>
std::complex<int64_t>
std::complex<uint64_t>
```

#### 构造函数

-   第1-125页的“复制构造函数”
-   第1-125页的“复制赋值运算符”
-   第1-125页的“移动构造函数”
-   第1-126页的“移动赋值运算符”

##### 复制构造函数

```
TypedIterator(const TypedIterator<T>& rhs)
```

**描述**
创建一个 `TypedIterator` 对象的副本。

**参数**
`const TypedIterator<T>& rhs` 要复制的值。

**抛出**
无

##### 复制赋值运算符

```
TypedIterator<T>& operator=(const TypedIterator<T>& rhs)
```

**描述**
为 `TypedIterator` 对象赋一个新值。

**参数**
`const TypedIterator<T>& rhs` 要赋的值。

**返回**
`TypedIterator<T>&` 更新后的实例。

**抛出**
无

##### 移动构造函数

```
TypedIterator(TypedIterator<T> &&rhs)
```

**描述**
将 `TypedIterator` 对象的内容移动到一个新实例中。

**参数**

| TypedIterator<T>&& rhs | 要移动的值。 |
|---|---|

**抛出**
无

##### 移动赋值运算符

```
TypedIterator<T>& operator=(TypedIterator<T>&& rhs)
```

**描述**
将输入传输到此 `TypedIterator` 对象。

**参数**

| TypedIterator<T>&& rhs | 要传输的值。 |
|---|---|

**返回**

| TypedIterator<T>& | 更新后的实例。 |
|---|---|

**抛出**
无

#### 版本历史

在 R2017b 中引入

**另请参阅**

```
matlab::data::ColumnMajorIterator<T> | matlab::data::RowMajorIterator<T>
```

### matlab::data::apply_visitor

对数组调用访问者类

#### 描述

`auto apply_visitor(Array a, V visitor)` 根据数组类型分派到访问者类操作。

使用 `apply_visitor` 传入一个 `Array` 实例或其子类之一以及一个访问者函子，并调用用户定义函子中必须定义的 `operator()` 方法，并传入适当的具象数组类型。

#### 包含

命名空间：`matlab::data`
包含 `ArrayVisitors.hpp`

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `matlab::data::Array a&&` | 要用访问者类操作的 `matlab::data::Array`，传递方式：<br>• 按值<br>• 按常量左值引用<br>• 按右值引用<br>• 按非常量左值引用<br><br>要修改原始数组，请将其按 `右值引用` 传递给 `operator()` 方法并返回修改后的数组。然后调用代码应将返回的数组移动到旧数组中。由于写时复制行为，按 `非常量左值引用` 传递不会修改原始数组。 |
| `visitor class V&&` | 用户提供的访问者对象，传递方式：<br>• 按值<br>• 按常量左值引用<br>• 按右值引用<br>• 按非常量左值引用 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `auto` | 访问者返回的输出。 |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

**主题**
“使用访问者模式操作 C++ 数组”

### matlab::data::apply_visitor_ref

对数组引用调用访问者类

#### 描述

`auto apply_visitor_ref(const ArrayRef& a, V visitor)` 根据数组引用类型分派到访问者类操作。

#### 包含

命名空间：`matlab::data`
包含 `ArrayVisitors.hpp`

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const matlab::data::ArrayRef& a` | 一个 `matlab::data::ArrayRef` 引用，指向要用访问者类操作的数组。 |
| `visitor class V` | 用户提供的访问者类。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `auto` | 访问者返回的输出。 |

#### 版本历史

在 R2017b 中引入

#### 另请参阅

**主题**
“使用访问者模式操作 C++ 数组”

### matlab::mex::Function

C++ MEX 函数的基类

#### 描述

你在 C++ MEX 函数中实现的 `MexFunction` 类必须继承自 `matlab::mex::Function` 类。`matlab::mex::Function` 类支持访问 C++ 引擎 API，并定义了一个虚函数 `operator()`，你的 `MexFunction` 类必须重写此函数。

#### 类详情

命名空间：`matlab::mex`
包含：`mexAdapter.hpp` — 仅在实现 `MexFunction` 类时包含此文件一次

##### 成员函数

-   第1-130页的“operator()”
-   第1-130页的“getEngine”
-   第1-131页的“mexLock”
-   第1-131页的“mexUnlock”
-   第1-131页的“getFunctionName”

##### operator()

```
virtual void operator()(ArgumentList outputs, ArgumentList inputs)
```

你必须在 `MexFunction` 类中重写的函数调用运算符。此运算符使你的 `MexFunction` 类的实例可以像函数一样被调用。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `matlab::mex::ArgumentList outputs` | 返回给 MATLAB 的 `matlab::data::Array` 对象集合 |
| `matlab::mex::ArgumentList inputs` | 从 MATLAB 传递给 MEX 函数的 `matlab::data::Array` 对象集合 |

#### 示例

```
class MexFunction : public matlab::mex::Function {
public:
    void operator()(matlab::mex::ArgumentList outputs, matlab::mex::ArgumentList inputs) {
        ...
    }
}
```

##### getEngine

```
std::shared_ptr<matlab::engine::MATLABEngine> getEngine()
```

返回一个指向 `MATLABEngine` 对象的指针，该指针支持访问 C++ 引擎 API。

###### 返回

```
std::shared_ptr<matlab::engine::MATLABEngine> 指向 MATLABEngine 对象的指针
```

#### 示例

调用 MATLAB `clear` 函数。

```
std::shared_ptr<MATLABEngine> matlabPtr = getEngine();
matlabPtr->eval(matlab::engine::convertUTF8StringToUTF16String("clear"));
```

##### mexLock

```
void mexLock()
```

防止 MEX 文件从内存中清除。不要从用户线程调用 `mexLock` 或 `mexUnlock`。

#### 示例

锁定 MEX 文件。

```
mexLock();
```

##### mexUnlock

```
void mexUnlock()
```

解锁 MEX 文件并允许从内存中清除该文件。不要从用户线程调用 `mexLock` 或 `mexUnlock`。

#### 示例

解锁 MEX 文件。

```
mexUnlock();
```

##### getFunctionName

```
std::u16string getFunctionName() const
```

返回 MEX 函数的名称，即源文件的名称。

#### 示例

获取当前正在执行的 MEX 函数的文件名。

```
std::u16string fileName = getFunctionName();
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

```
matlab::mex::ArgumentList
```

#### 主题

“C++ MEX API”
“C++ MEX 函数的结构”

### matlab::mex::ArgumentList

C++ MEX 函数输入和输出的容器

#### 描述

C++ MEX 函数将输入和输出作为包含在 `matlab::mex::ArgumentList` 对象中的 `matlab::data::Array` 对象传递。`MexFunction::operator()` 接受两个参数，一个用于输入，一个用于输出，定义为 `matlab::mex::ArgumentList`。

`ArgumentList` 是一个包装器，支持对保存输入和输出数据的底层集合进行迭代。

#### 类详情

命名空间：`matlab::mex`
包含：`mex.hpp`

##### 成员函数

-   第1-133页的“operator[ ]”
-   第1-134页的“begin”
-   第1-134页的“end”
-   第1-134页的“size”
-   第1-135页的“empty”

##### operator[ ]

```
matlab::data::Array operator[](size_t idx)
```

支持使用 `[]` 索引访问 `ArgumentList` 的元素。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `size_t idx` | 输入数组元素的索引，这些元素是 MEX 函数的输入参数 |

###### 返回

| 返回类型 | 描述 |
| :--- | :--- |
| `matlab::data::Array` | 指向 `ArgumentList` 数组中第一个元素的迭代器 |

#### 示例

从 MATLAB 调用一个 MEX 函数，传入一个数组、一个标量和一个字符向量作为输入，以及一个输出：

```
a = myMEXFunction(array, scalar, 'character vector')
```

将第一个输入参数赋给一个 `TypedArray`，第二个输入赋给一个标量 `const double`（假设两者在 MATLAB 中都是 `double` 类型），第三个输入赋给一个 `matlab::data::CharArray`。

```
void operator()(matlab::mex::ArgumentList outputs, matlab::mex::ArgumentList inputs) {
    matlab::data::TypedArray<double> inArray = inputs[0];
    const double inScalar = inputs[1][0];
    matlab::data::CharArray inChar = inputs[2];
    result = ...
    outputs[0] = result;
}
```

##### begin

```
iterator_type begin()
```

返回一个指向 `ArgumentList` 数组中第一个元素的迭代器。

###### 返回

| 返回类型 | 描述 |
| :--- | :--- |
| `iterator_type` | 指向 `ArgumentList` 数组中第一个元素的迭代器 |

#### 示例

从输入参数构建一个向量。

```
void operator()(matlab::mex::ArgumentList outputs, matlab::mex::ArgumentList inputs) {
    std::vector<matlab::data::TypedArray<double>> vectorDoubles(inputs.begin(), inputs.end());
    ...
}
```

##### end

```
iterator_type end()
```

返回一个指向 `ArgumentList` 数组中最后一个元素之后的迭代器。

###### 返回

| 返回类型 | 描述 |
| :--- | :--- |
| `iterator_type` | 指向 `ArgumentList` 数组中最后一个元素之后的迭代器 |

##### size

```
size_t size()
```

返回参数列表中的元素数量。用于检查调用点指定的输入和输出数量。

###### 返回

| 返回类型 | 描述 |
| :--- | :--- |
| `size_t` | `ArgumentList` 数组的大小 |

#### 示例

确定 MEX 函数是否以三个输入参数调用。

```
class MexFunction : public matlab::mex::Function {
public:
    void operator()(matlab::mex::ArgumentList outputs, matlab::mex::ArgumentList inputs) {
        if (inputs.size() == 3) {
            // MEX 函数以三个输入参数调用
            ...
        }
    }
}
```

##### empty

`bool empty()`

返回一个逻辑值，指示参数列表是否为空。

#### 返回值

| bool | 如果参数列表为空（`size() == 0`），则返回逻辑真值。 |
| :--- | :--- |

#### 示例

判断 MEX 函数是否在没有输入参数的情况下被调用。

```cpp
class MexFunction : public matlab::mex::Function {
public:
    void operator()(matlab::mex::ArgumentList outputs, matlab::mex::ArgumentList inputs) {
        if (inputs.empty()) {
            // MEX 函数在没有输入参数的情况下被调用
            ...
        }
    }
}
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

`matlab::mex::Function`

#### 主题

- "C++ MEX API"
- "C++ MEX 函数的结构"

### matlab::engine::MATLABEngine

从 C++ 程序评估 MATLAB 函数

#### 描述

`matlab::engine::MATLABEngine` 类使用一个 MATLAB 进程作为 C++ 的计算引擎。此类提供了 C++ 语言与 MATLAB 之间的接口，使您能够从 C++ 程序中评估 MATLAB 函数和表达式。

#### 类详情

命名空间：`matlab::engine`
包含头文件：`MatlabEngine.hpp`

##### 成员函数

- "feval"，见第 1-136 页
- "fevalAsync"，见第 1-139 页
- "eval"，见第 1-140 页
- "evalAsync"，见第 1-141 页
- "getVariable"，见第 1-142 页
- "getVariableAsync"，见第 1-143 页
- "setVariable"，见第 1-143 页
- "setVariableAsync"，见第 1-144 页
- "getProperty"，见第 1-145 页
- "getPropertyAsync"，见第 1-146 页
- "setProperty"，见第 1-147 页
- "setPropertyAsync"，见第 1-148 页

##### feval

```cpp
std::vector<matlab::data::Array> feval(const matlab::engine::String &function,
    const size_t numReturned,
    const std::vector<matlab::data::Array> &args,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

matlab::data::Array feval(const matlab::engine::String &function,
    const std::vector<matlab::data::Array> &args,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

matlab::data::Array feval(const matlab::engine::String &function,
    const matlab::data::Array &arg,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

ResultType feval(const matlab::engine::String &function,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output,
    const std::shared_ptr<matlab::engine::StreamBuffer> &error,
    RhsArgs&&... rhsArgs )

ResultType feval(const matlab::engine::String &function,
    RhsArgs&&... rhsArgs)
```

#### 描述

同步评估带有输入参数的 MATLAB 函数。使用 `feval` 将参数从 C++ 传递到 MATLAB，并将结果从 MATLAB 返回到 C++。

输入和输出可以是 MATLAB Data Array API 定义的类型，也可以是原生 C++ 类型。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const matlab::engine::String &function` | 要评估的 MATLAB 函数或脚本的名称。将名称指定为 `std::u16string`。此外，您也可以将此参数指定为 `std::string`。 |
| `const size_t numReturned` | 返回值的数量 |
| `const std::vector<matlab::data::Array> &args` | 以 `std::vector` 形式传递给 MATLAB 函数的多个输入参数。该向量在 MATLAB 中被转换为列数组。 |
| `const matlab::data::Array arg` | 传递给 MATLAB 函数的单个输入参数。 |
| `const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>()` | 用于存储 MATLAB 函数标准输出的流缓冲区。 |
| `const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>()` | 用于存储 MATLAB 函数错误消息的流缓冲区。 |
| `RhsArgs&&... rhsArgs` | 用于函数输入的原生 C++ 数据类型。`feval` 接受以下 C++ 数据类型的标量输入：`bool`、`int8_t`、`int16_t`、`int32_t`、`int64_t`、`uint8_t`、`uint16_t`、`uint32_t`、`uint64_t`、`float`、`double`。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `std::vector<matlab::data::Array>` | 从 MATLAB 函数返回的输出。 |
| `matlab::data::Array` | 从 MATLAB 函数返回的单个输出。 |
| `ResultType` | 以用户指定类型从 MATLAB 函数返回的输出。如果返回多个参数，可以是 `std::tuple`。 |

#### 异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::engine::MATLABNotAvailableException` | MATLAB 会话不可用。 |
| `matlab::engine::MATLABExecutionException` | 函数中存在 MATLAB 运行时错误。 |
| `matlab::engine::TypeConversionException` | MATLAB 函数的结果无法转换为指定类型。 |
| `matlab::engine::MATLABSyntaxException` | MATLAB 函数中存在语法错误。 |

#### 示例

此示例将一个数值数组传递给 MATLAB 函数。代码执行以下步骤：

- 从一个 double 类型的数值向量创建一个维度为 2x3 的 `matlab::data::Array`。
- 启动一个共享的 MATLAB 会话。
- 将数据数组传递给 MATLAB 的 `sqrt` 函数，并将结果返回给 C++。

```cpp
#include "MatlabDataArray.hpp"
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::vector<double> cppData{ 4, 8, 12, 16, 20, 24 };

// 创建一个 2x3 的 matlab 数据数组
matlab::data::ArrayFactory factory;
auto inputArray = factory.createArray({ 2, 3 }, cppData.cbegin(), cppData.cend());

// 启动 MATLAB 引擎
std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();

// 将数据数组传递给 MATLAB sqrt 函数
// 并返回结果。
auto result = matlabPtr->feval(u"sqrt", inputArray);
```

当使用原生 C++ 类型调用 `feval` 时，输入参数仅限于标量值。例如，此代码返回一个标量值的平方根。

```cpp
#include "MatlabEngine.hpp"
using namespace matlab::engine;

// 同步启动 MATLAB 引擎
std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();

// 调用 sqrt 函数
double result = matlabPtr->feval<double>(u"sqrt", double(27));
```

对于返回多个输出参数的函数，您可以使用 MATLAB 数据 API，或者如果使用 C++ 类型，则可以使用 `std::tuple`。有关示例，请参阅“使用原生 C++ 类型调用函数”。

## 相关主题

- "从 C++ 调用 MATLAB 函数"
- "C++ 的 MATLAB 数据 API"

##### fevalAsync

```cpp
FutureResult<std::vector<matlab::data::Array>> fevalAsync(const matlab::engine::String &function,
    const size_t numReturned,
    const std::vector<matlab::data::Array> &args,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

FutureResult<matlab::data::Array> fevalAsync(const matlab::engine::String &function,
    const std::vector<matlab::data::Array> &args,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

FutureResult<matlab::data::Array> fevalAsync(const matlab::engine::String &function,
    const matlab::data::Array &arg,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>(),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>())

FutureResult<ResultType> fevalAsync(const matlab::engine::String &function,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output,
    const std::shared_ptr<matlab::engine::StreamBuffer> &error,
    RhsArgs&&... rhsArgs)

FutureResult<ResultType> fevalAsync(const matlab::engine::String &function,
    RhsArgs&&... rhsArgs)
```

#### 描述

异步评估带有输入参数和返回值的 MATLAB 函数。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const matlab::engine::String &function` | 要评估的 MATLAB 函数或脚本的名称。将名称指定为 `std::u16string`。此外，您也可以将此参数指定为 `std::string`。 |
| `const size_t numReturned` | 返回值的数量 |
| `const std::vector<matlab::data::Array> &args` | 以 `std::vector` 形式传递给 MATLAB 函数的多个输入参数。该向量在 MATLAB 中被转换为列数组。 |
| `const matlab::data::Array arg` | 传递给 MATLAB 函数的单个输入参数。 |
| `const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer>()` | 用于存储 MATLAB 函数标准输出的流缓冲区。 |
| `const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer>()` | 用于存储 MATLAB 函数错误消息的流缓冲区。 |

## 1 API 参考

| RhsArgs&&... rhsArgs | 用于函数输入的原生 C++ 数据类型。`feval` 接受以下 C++ 数据类型的标量输入：`bool`、`int8_t`、`int16_t`、`int32_t`、`int64_t`、`uint8_t`、`uint16_t`、`uint32_t`、`uint64_t`、`float`、`double`。 |

#### 返回值

| FutureResult | 一个 `FutureResult` 对象，用于获取调用 MATLAB 函数的结果。 |

#### 异常

无

#### 示例

此示例异步地将标量 double 值 12.7 传递给 MATLAB 的 `sqrt` 函数。然后使用 `FutureResult` 来获取结果。

```
#include "MatlabDataArray.hpp"
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
    matlab::data::ArrayFactory factory;
    matlab::data::Array argument = factory.createScalar<double>(12.7);
    FutureResult<matlab::data::Array> future = matlabPtr->fevalAsync(u"sqrt", std::move(argument));
    ...
    matlab::data::TypedArray<double> result = future.get();
```

## 相关主题

“异步调用函数”

##### eval

```
void eval(const matlab::engine::String &statement,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer> (),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer> ())
```

#### 描述

以字符串形式同步执行 MATLAB 语句。

#### 参数

| const matlab::engine::String &statement | 要执行的 MATLAB 语句 |
| const std::shared_ptr<matlab::engine::StreamBuffer> &output | 用于存储 MATLAB 语句标准输出的流缓冲区。 |
| const std::shared_ptr<matlab::engine::StreamBuffer> &error | 用于存储 MATLAB 命令错误消息的流缓冲区。 |

#### 异常

- `matlab::engine::MATLABNotAvailableException` MATLAB 会话不可用。
- `matlab::engine::MATLABExecutionException` MATLAB 语句中存在运行时错误。
- `matlab::engine::MATLABSyntaxException` MATLAB 语句中存在语法错误。

#### 示例

此示例执行以下 MATLAB 语句。

```
a = sqrt(12.7);
```

该语句在 MATLAB 基础工作区中创建变量 `a`。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlabPtr->eval(u"a = sqrt(12.7);");
```

## 相关主题

“从 C++ 执行 MATLAB 语句”

##### evalAsync

```
FutureResult<void> evalAsync(const matlab::engine::String &str,
    const std::shared_ptr<matlab::engine::StreamBuffer> &output = std::shared_ptr<matlab::engine::StreamBuffer> (),
    const std::shared_ptr<matlab::engine::StreamBuffer> &error = std::shared_ptr<matlab::engine::StreamBuffer> ())
```

#### 描述

以字符串形式异步执行 MATLAB 语句。

#### 参数

| const matlab::engine::String& str | 要执行的 MATLAB 语句 |
| const std::shared_ptr<matlab::engine::StreamBuffer> & output | 用于存储 MATLAB 语句标准输出的流缓冲区。 |
| const std::shared_ptr<matlab::engine::StreamBuffer> & error | 用于存储 MATLAB 命令错误消息的流缓冲区。 |

#### 返回值

| FutureResult | 一个 FutureResult 对象，用于等待 MATLAB 语句完成。 |

#### 异常

无

#### 示例

此示例异步执行以下 MATLAB 语句。

```
a = sqrt(12.7);
```

该语句在 MATLAB 基础工作区中创建变量 `a`。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
FutureResult<void> future = matlabPtr->evalAsync(u"a = sqrt(12.7);");
```

## 相关主题

“从 C++ 执行 MATLAB 语句”

##### getVariable

```
matlab::data::Array getVariable(const matlab::engine::String &varName,
    matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE)
```

#### 描述

从 MATLAB 基础或全局工作区获取变量。

#### 参数

| const matlab::engine::String& varName | MATLAB 工作区中变量的名称。将名称指定为 std::u16string。此外，您也可以将此参数指定为 std::string。 |
| matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE | 要从中获取变量的 MATLAB 工作区（BASE 或 GLOBAL）。有关更多信息，请参见 global。 |

#### 返回值

| matlab::data::Array | 从 MATLAB 基础或全局工作区获取的变量 |

#### 异常

| matlab::engine::MATLABNotAvailableException | MATLAB 会话不可用。 |
| matlab::engine::MATLABExecutionException | 请求的变量在指定的 MATLAB 基础或全局工作区中不存在。 |

#### 示例

此示例从 MATLAB 基础工作区获取名为 `varName` 的变量。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlab::data::Array varName = matlabPtr->getVariable(u"varName");
```

## 相关主题

“将变量从 MATLAB 传递到 C++”

##### getVariableAsync

```
FutureResult<matlab::data::Array> getVariableAsync(const matlab::engine::String &varName,
    matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE)
```

#### 描述

异步地从 MATLAB 基础或全局工作区获取变量。

#### 参数

| const matlab::engine::String& varName | MATLAB 工作区中变量的名称。将名称指定为 std::u16string。此外，您也可以将此参数指定为 std::string。 |
| matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE | 要从中获取变量的 MATLAB 工作区（BASE 或 GLOBAL）。有关更多信息，请参见 global。 |

#### 返回值

| FutureResult | 一个 FutureResult 对象，您可以用它来获取从 MATLAB 工作区获取的变量（作为 matlab.data.Array）。 |

#### 异常

无

#### 示例

此示例异步地从 MATLAB 基础工作区获取名为 `varName` 的变量。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
FutureResult<matlab::data::Array> future = matlabPtr->getVariableAsync(u"varName");
...
matlab::data::Array varName = future.get();
```

## 相关主题

“将变量从 MATLAB 传递到 C++”

##### setVariable

```
void setVariable(const matlab::engine::String &varName,
    const matlab::data::Array &var,
    matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE)
```

#### 描述

将变量放入 MATLAB 基础或全局工作区。如果 MATLAB 工作区中存在同名变量，`setVariable` 会覆盖它。

#### 参数

| const matlab::engine::String& varName | 要在 MATLAB 工作区中创建的变量的名称。将名称指定为 std::u16string。此外，您也可以将此参数指定为 std::string。 |
| const matlab::data::Array var | 要在 MATLAB 工作区中创建的变量的值 |
| matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE | 将变量放入 MATLAB 的 BASE 或 GLOBAL 工作区。有关更多信息，请参见 global。 |

#### 异常

| matlab::engine::MATLABNotAvailableException | MATLAB 会话不可用。 |

#### 示例

此示例将名为 `data` 的变量放入 MATLAB 基础工作区。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlab::data::Array data = factory.createArray<double>({ 1, 3 }, { 4, 8, 6 });
matlabPtr->setVariable(u"data", data);
```

## 相关主题

“将变量从 C++ 传递到 MATLAB”

##### setVariableAsync

```
FutureResult<void> setVariableAsync(const matlab::engine::String &varName,
    const matlab::data::Array var,
    matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE)
```

#### 描述

异步地将变量放入 MATLAB 基础或全局工作区。如果 MATLAB 基础工作区中存在同名变量，`setVariableAsync` 会覆盖它。

#### 参数

| const matlab::engine::String& varName | 要在 MATLAB 工作区中创建的变量的名称。将名称指定为 std::u16string。此外，您也可以将此参数指定为 std::string。 |
| const matlab::data::Array var | 要在 MATLAB 工作区中创建的变量的值 |

##### setVariable

```
matlab::engine::WorkspaceType workspaceType = matlab::engine::WorkspaceType::BASE
```

将变量放入 MATLAB 的 BASE 或 GLOBAL 工作区。更多信息，请参阅 global。

#### 异常

无

#### 示例

此示例将名为 `data` 的变量放入 MATLAB 基础工作区。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlab::data::Array data = factory.createArray<double>({ 1, 3 }, { 4., 8., 6. });
FutureResult<void> future = matlabPtr->setVariableAsync(u"data", data);
```

### 相关主题

“从 MATLAB 向 C++ 传递变量”

##### getProperty

```
matlab::data::Array getProperty(const matlab::data::Array &objectArray,
    size_t index,
    const matlab::engine::String &propertyName)

matlab::data::Array getProperty(const matlab::data::Array &object,
    const matlab::engine::String &propertyName)
```

#### 描述

获取对象属性的值。如果对象输入参数是对象数组，请指定对应于要获取其属性值的对象的数组元素索引。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const matlab::data::Array &objectArray` | MATLAB 对象数组 |
| `const matlab::data::Array &object` | 标量 MATLAB 对象 |
| `size_t index` | 对象数组的从零开始的索引，指定要返回其属性值的数组中的对象 |
| `const matlab::engine::String &propertyName` | 属性的名称。将名称指定为 `std::u16string`。此外，也可以将此参数指定为 `std::string`。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `matlab::data::Array` | 命名属性的值 |

#### 异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::engine::MATLABNotAvailableException` | MATLAB 会话不可用。 |
| `matlab::engine::MATLABExecutionException` | 属性不存在。 |

#### 示例

此示例在 try/catch 块中使用 `MATLABEngine::eval` 计算一个 MATLAB 语句。`MATLABEngine::getVariable` 成员函数返回异常对象。`MATLABEngine::getProperty` 将异常消息属性值作为 `matlab::data::CharArray` 返回。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlabPtr->eval(u"try; surf(4); catch me; end");
matlab::data::Array mException = matlabPtr->getVariable(u"me");
matlab::data::CharArray message = matlabPtr->getProperty(mException, u"message");
std::cout << "messages is: " << message.toAscii() << std::endl;
```

### 相关主题

“获取 MATLAB 对象并访问属性”

##### getPropertyAsync

```
FutureResult<matlab::data::Array> getPropertyAsync(const matlab::data::Array &objectArray,
    size_t index,
    const matlab::engine::String &propertyName)

FutureResult<matlab::data::Array> getPropertyAsync(const matlab::data::Array &object,
    const matlab::engine::String &propertyName)
```

#### 描述

异步获取对象属性的值。如果对象输入参数是对象数组，请指定对应于要获取其属性值的对象的数组元素索引。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const matlab::data::Array &objectArray` | MATLAB 对象数组 |
| `const matlab::data::Array &object` | 标量 MATLAB 对象 |
| `size_t index` | 对象数组的从零开始的索引，指定要返回其属性值的数组中的对象 |
| `const matlab::engine::String &propertyName` | 属性的名称。将名称指定为 `std::u16string`。此外，也可以将此参数指定为 `std::string`。 |

#### 返回值

| 返回类型 | 描述 |
| :--- | :--- |
| `FutureResult` | 用于同步操作的 FutureResult 对象。 |

#### 异常

无

#### 示例

此示例在 try/catch 块中使用 `MATLABEngine::eval` 计算一个 MATLAB 语句。`MATLABEngine::getVariable` 成员函数返回异常对象。`MATLABEngine::getPropertyAsync` 返回一个 `FutureResult`，您可使用它来获取异常消息属性值作为 `matlab::data::CharArray`。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlabPtr->eval(u"try;surf(4);catch me;end");
matlab::data::Array mException = matlabPtr->getVariable(u"me");
FutureResult<matlab::data::Array> future = matlabPtr->getPropertyAsync(mException, u"message");
matlab::data::CharArray message = future.get();
std::cout << "messages is: " << message.toAscii() << std::endl;
```

### 相关主题

“获取 MATLAB 对象并访问属性”

##### setProperty

```
void setProperty(matlab::data::Array &objectArray,
    size_t index,
    const matlab::engine::String &propertyName,
    const matlab::data::Array &propertyValue)

void setProperty(matlab::data::Array &object,
    const matlab::engine::String &propertyName,
    const matlab::data::Array &propertyValue)
```

#### 描述

设置对象属性的值。如果对象输入参数是对象数组，请指定对应于要设置其属性值的对象的数组元素索引。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `matlab::data::Array &objectArray` | MATLAB 对象数组 |
| `matlab::data::Array &object` | 标量 MATLAB 对象 |
| `size_t index` | 对象数组的从零开始的索引，指定要设置其属性值的数组中的对象 |
| `const matlab::engine::String &propertyName` | 要设置的属性的名称。将名称指定为 `std::u16string`。此外，也可以将此参数指定为 `std::string`。 |
| `const matlab::data::Array &propertyValue` | 分配给属性的值 |

#### 异常

| 异常 | 描述 |
| :--- | :--- |
| `matlab::engine::MATLABNotAvailableException` | MATLAB 会话不可用。 |
| `matlab::engine::MATLABExecutionException` | 属性不存在。 |

#### 示例

此示例展示如何设置 MATLAB 对象属性。它创建一个 MATLAB 图形并返回线条句柄对象。将线条的 `LineStyle` 属性值设置为字符 `:` 会更改 MATLAB 中线条对象的属性值并更新图形的线条样式。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlab::data::ArrayFactory factory;
matlab::data::Array yData = factory.createArray<double>({ 1, 5 }, { 4.0, 11.0, 4.7, 36.2, 72.3 });
matlab::data::Array lineHandle = matlabPtr->feval(u"plot", yData);
matlab::data::CharArray lineStyle = factory.createCharArray(":");
matlabPtr->setProperty(lineHandle, u"LineStyle", lineStyle);
```

### 相关主题

“在 MATLAB 对象上设置属性”

##### setPropertyAsync

```
FutureResult<void> setPropertyAsync(matlab::data::Array &objectArray,
    size_t index,
    const matlab::engine::String &propertyName,
    const matlab::data::Array &propertyValue)

FutureResult<void> setPropertyAsync(matlab::data::Array &object,
    const matlab::engine::String &propertyName,
    const matlab::data::Array &propertyValue)
```

#### 描述

异步设置对象属性的值。如果对象输入参数是对象数组，请指定对应于要设置其属性值的对象的数组元素索引。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `matlab::data::Array &objectArray` | MATLAB 对象数组 |
| `matlab::data::Array &object` | 标量 MATLAB 对象 |
| `size_t index` | 对象数组的从零开始的索引，指定要设置其属性值的数组中的对象 |
| `const matlab::engine::String &propertyName` | 要设置的属性的名称。将名称指定为 `std::u16string`。此外，也可以将此参数指定为 `std::string`。 |
| `const matlab::data::Array &propertyValue` | 分配给属性的值。 |

#### 异常

无

#### 示例

此示例展示如何异步设置 MATLAB 对象属性。它创建一个 MATLAB 图形并返回线条句柄对象。将线条的 `LineStyle` 属性设置为字符 `:` 会更改 MATLAB 中对象的属性值并更新图形的线条样式。

```
#include "MatlabEngine.hpp"
using namespace matlab::engine;

std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
matlab::data::ArrayFactory factory;
matlab::data::Array yData = factory.createArray<double>({ 1, 5 }, { 4.0, 11.0, 4.7, 36.2, 72.3 });
matlab::data::Array lineHandle = matlabPtr->feval(u"plot", yData);
matlab::data::CharArray lineStyle = factory.createCharArray(":");
FutureResult<void> future = matlabPtr->setPropertyAsync(lineHandle, u"LineStyle", lineStyle);
```

### 相关主题

“在 MATLAB 对象上设置属性”

#### 版本历史

在 R2017b 中引入

### matlab::engine::connectMATLAB

同步连接到共享 MATLAB 会话

#### 描述

```cpp
std::unique_ptr<MATLABEngine> connectMATLAB()

std::unique_ptr<MATLABEngine> connectMATLAB(const matlab::engine::String& name)
```

同步连接到本地计算机上的共享 MATLAB 会话。

- 如果您指定了共享 MATLAB 会话的名称，但引擎找不到具有该名称的会话，引擎将抛出异常。
- 如果您未指定名称且没有可用的共享 MATLAB 会话，引擎将启动一个新的共享 MATLAB 会话。不会启动 MATLAB 桌面。
- 如果您未指定名称且有可用的共享 MATLAB 会话，引擎将连接到第一个可用的会话。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

| const matlab::engine::String& name | 共享 MATLAB 会话的名称 |
| --- | --- |

#### 返回值

std::unique_ptr<MATLABEngine> 指向 MATLABEngine 对象的指针

#### 异常

matlab::engine::EngineException 如果函数无法连接到指定的 MATLAB 会话，则抛出异常。

#### 示例

##### 连接到共享 MATLAB 会话

连接到名为 my_matlab 的共享 MATLAB 会话。

```cpp
std::unique_ptr<MATLABEngine> matlabPrt = connectMATLAB(u"my_matlab");
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::connectMATLABAsync

#### 主题

"从 C++ 启动 MATLAB 会话"

### matlab::engine::connectMATLABAsync

异步连接到共享 MATLAB 会话

#### 描述

```cpp
FutureResult<std::unique_ptr<MATLABEngine>> connectMATLABAsync()

FutureResult<std::unique_ptr<MATLABEngine>> connectMATLABAsync(const matlab::engine::String& name)
```

异步连接到本地计算机上的共享 MATLAB 会话。

- 如果您指定了共享 MATLAB 会话的名称，但引擎找不到具有该名称的会话，引擎将抛出异常。
- 如果您未指定名称且没有可用的共享 MATLAB 会话，引擎将启动一个新的共享 MATLAB 会话。不会启动 MATLAB 桌面。
- 如果您未指定名称且有可用的共享 MATLAB 会话，引擎将连接到第一个可用的会话。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

| const matlab::engine::String& name | 共享 MATLAB 会话的名称 |
| --- | --- |

#### 返回值

FutureResult<std::unique_ptr<MATLABEngine>> 一个 FutureResult 对象，您可以用它来获取指向 MATLABEngine 的指针

#### 示例

##### 异步连接到共享 MATLAB 会话

异步连接到名为 my_matlab 的共享 MATLAB 会话。使用 FutureResult get 方法检索指向 MATLABEngine 对象的指针。

```cpp
#include "MatlabEngine.hpp"
void asyncConnect() {
    using namespace matlab::engine;
    // 查找并连接到共享 MATLAB 会话
    FutureResult<std::unique_ptr<MATLABEngine>> future = connectMATLABAsync(u"my_matlab");
    ...
    std::unique_ptr<MATLABEngine> matlabPtr = future.get();
}
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::connectMATLAB

#### 主题

"将 C++ 连接到正在运行的 MATLAB 会话"

### matlab::engine::convertUTF8StringToUTF16String

将 UTF-8 字符串转换为 UTF-16 字符串

#### 描述

```cpp
std::basic_string<char16_t> convertUTF8StringToUTF16String(const std::string& utf8string)
```

将 UTF-8 字符串转换为 UTF-16 字符串。使用此函数将 ASCII 字符串转换为 MATLAB C++ 引擎函数使用的 matlab::engine::String 字符串。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

| const std::string& utf8string | 一个 UTF-8 字符串 |
| --- | --- |

#### 返回值

| std::basic_string<char16_t> | 一个 UTF-16 字符串 |
| --- | --- |

#### 异常

| matlab::engine::OutofMemoryException | 函数无法分配内存。 |
| --- | --- |
| matlab::engine::TypeConversionException | 输入类型无法转换为 std::basic_string<char16_t>。 |

#### 示例

##### 转换字符串

将 UTF-8 字符串转换为 matlab::engine::String（UTF-16 字符串）。

```cpp
std::u16string matlabStatement = convertUTF8StringToUTF16String("sRoot = sqrt(12.7);");
```

##### 替代转换

如果您使用的 C++ 编译器支持使用 "u" 前缀创建 UTF-16 编码的字符串字面量，则可以使用此方法为引擎函数创建输入。例如，此代码定义了一个包含 MATLAB 语句的变量，该语句为 UTF-16 字符串。

```cpp
std::u16string matlabStatement = u"sRoot = sqrt(12.7);";
```

有关支持的编译器的最新列表，请参阅支持和兼容的编译器网站。

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::String | matlab::engine::convertUTF16StringToUTF8String

### matlab::engine::convertUTF16StringToUTF8String

将 UTF-16 字符串转换为 UTF-8 字符串

#### 描述

```cpp
std::string convertUTF16StringToUTF8String(const std::basic_string<char16_t>& utf16string)
```

将 UTF-16 字符串转换为 UTF-8 字符串。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

| const std::basic_string<char16_t>& utf16string | 一个 UTF-16 字符串 |
| --- | --- |

#### 返回值

| std::string | 一个 UTF-8 字符串 |
| --- | --- |

#### 异常

| matlab::engine::OutofMemoryException | 函数无法分配内存。 |
| --- | --- |
| matlab::engine::TypeConversionException | 输入类型无法转换为 std::string。 |

#### 示例

##### 转换字符串

将 matlab::engine::String（UTF-16 字符串）转换为 std::string（UTF-8 字符串）。

```cpp
matlab::engine::String matlabStatement = (u"sqrt(12.7);");
std::string cmdString = convertUTF16StringToUTF8String(matlabStatement);
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::String | matlab::engine::convertUTF8StringToUTF16String

### matlab::engine::findMATLAB

同步查找共享 MATLAB 会话

#### 描述

```cpp
std::vector<String> findMATLAB()
```

查找本地计算机上的所有共享 MATLAB 会话。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

无

#### 返回值

std::vector<String> 一个包含本地计算机上所有共享 MATLAB 会话名称的向量，如果没有可用的共享 MATLAB 会话，则返回空向量

#### 异常

matlab::engine::EngineException 如果在搜索共享 MATLAB 会话时调用失败，则抛出异常。

#### 示例

##### 同步查找共享 MATLAB 会话

```cpp
std::vector<String> names = findMATLAB();
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::findMATLABAsync

### matlab::engine::findMATLABAsync

异步查找共享 MATLAB 会话

#### 描述

```cpp
FutureResult<std::vector<String>> findMATLABAsync()
```

异步查找本地计算机上的所有共享 MATLAB 会话。

#### 包含

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 参数

无

#### 返回值

FutureResult<std::vector<String>> 一个 FutureResult 对象，您可以用它来获取本地计算机上共享 MATLAB 会话的名称。

#### 示例

##### 异步查找共享 MATLAB 会话

异步查找本地计算机上所有共享 MATLAB 会话的名称。使用 FutureResult get 方法检索名称。

```cpp
FutureResult<std::vector<String>> futureNames = findMATLABAsync();
...
std::vector<String> matlabSessions = futureNames.get();
```

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::findMATLAB

### matlab::engine::FutureResult

从异步操作中检索结果

#### 描述

future result 是一个对象，您可以用它来检索 MATLAB 函数或语句的结果。FutureResult 类提供了 C++ std::future 类的所有成员函数。

#### 类详细信息

命名空间：matlab::engine
包含 MatlabEngine.hpp

#### 构造函数摘要

使用这些异步函数创建 FutureResult 对象：

- matlab::engine::MATLABEngine 定义的异步成员函数。
- matlab::engine::startMATLABAsync、matlab::engine::connectMATLABAsync 和 matlab::engine::findMATLABAsync。

#### 方法摘要

##### 成员函数

"cancel"（第 1-161 页）取消 FutureResult 对象持有的操作。

| 委托给 std::future 的成员函数 |
| --- |
| operator=, share, get, wait, wait_for, wait_until |

##### get 方法抛出的异常

| 异常 | 描述 |
| --- | --- |
| matlab::engine::EngineException | 无法启动或连接到 MATLAB 会话。 |
| matlab::engine::CancelException | 命令的执行被取消。 |
| matlab::engine::InterruptedException | 命令的评估被中断。 |
| matlab::engine::MATLABNotAvailableException | MATLAB 会话不可用。 |
| matlab::engine::MATLABSyntaxException | MATLAB 函数中存在语法错误。 |
| matlab::engine::MATLABExecutionException | 函数中存在 MATLAB 运行时错误。 |

## matlab::engine::TypeConversionException

MATLAB 函数的结果无法转换为指定类型。

### cancel

```cpp
bool FutureResult::cancel(bool allowInterrupt = true);
```

#### 描述

取消 MATLAB 函数或语句的求值。无法取消使用以下方式启动的异步操作：`matlab::engine::startMATLABAsync`、`matlab::engine::connectMATLABAsync` 或 `matlab::engine::findMATLABAsync`。

#### 参数

- `bool allowInterrupt` - 如果为 false，则在执行已开始时不中断。

#### 返回值

| 类型 | 描述 |
| :--- | :--- |
| `bool` | 如果执行已开始，命令是否被取消。 |

#### 示例

```cpp
bool flag = future.cancel();
```

###### 异常安全

不抛出异常。

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

#### 主题

- "异步调用函数"

### matlab::engine::startMATLAB

同步启动 MATLAB。

#### 描述

```cpp
std::unique_ptr<MATLABEngine> startMATLAB(const std::vector<String>& options = std::vector<String>())
```

在单独的进程中同步启动 MATLAB，并可指定 MATLAB 启动选项。

#### 包含

命名空间：`matlab::engine`
包含 `MatlabEngine.hpp`

#### 参数

- `const std::vector<String>& options` - 用于启动 MATLAB 的选项。您可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-162 页“不支持的启动选项”中列出的选项除外。有关选项列表，请参阅特定于平台的命令 `matlab` (Windows)、`matlab` (macOS) 或 `matlab` (Linux)。

#### 返回值

`std::unique_ptr<MATLABEngine>` - 指向 `MATLABEngine` 对象的指针。

#### 异常

- `matlab::engine::EngineException` - MATLAB 启动失败。

#### 不支持的启动选项

引擎不支持以下 MATLAB 启动选项：

- `-h`
- `-help`
- `-?`
- `-n`
- `-e`
- `-softwareopengl`
- `-logfile`

有关 MATLAB 启动选项的信息，请参阅“常用启动选项”。

#### 示例

##### 同步启动 MATLAB

同步启动 MATLAB 并返回指向 `MATLABEngine` 对象的唯一指针。

```cpp
std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
```

##### 启动带桌面的 MATLAB

```cpp
auto matlabApplication = matlab::engine::startMATLAB({u"-desktop"});
```

##### 使用选项启动 MATLAB

使用 `-nojvm` 选项启动 MATLAB 并返回指向 `MATLABEngine` 对象的唯一指针。

```cpp
std::vector<String> optionVec;
optionVec.push_back(u"-nojvm");
std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB(optionVec);
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::startMATLABAsync` | `matlab::engine::MATLABEngine`

#### 主题

- "从 C++ 启动 MATLAB 会话"

### matlab::engine::startMATLABAsync

异步启动 MATLAB。

#### 描述

```cpp
FutureResult<std::unique_ptr<MATLABEngine>> startMATLABAsync(const std::vector<String>& options = std::vector<String>())
```

在单独的进程中异步启动 MATLAB，并可指定 MATLAB 启动选项。

#### 包含

命名空间：`matlab::engine`
包含 `MatlabEngine.hpp`

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `const std::vector<String>& options` | 用于启动 MATLAB 的启动选项。您可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-164 页“不支持的启动选项”中列出的选项除外。有关选项列表，请参阅特定于平台的命令 `matlab` (Windows)、`matlab` (macOS) 或 `matlab` (Linux)。 |

#### 返回值

| 类型 | 描述 |
| :--- | :--- |
| `FutureResult<std::unique_ptr<MATLABEngine>>` | 用于获取指向 `MATLABEngine` 指针的 `FutureResult` 对象。 |

#### 不支持的启动选项

引擎不支持以下 MATLAB 启动选项：

- `-h`
- `-help`
- `-?`
- `-n`
- `-e`
- `-softwareopengl`
- `-logfile`

有关 MATLAB 启动选项的信息，请参阅“常用启动选项”。

#### 示例

##### 异步启动 MATLAB

异步启动 MATLAB 并返回一个 `FutureResult` 对象。使用 `FutureResult` 获取指向 `MATLABEngine` 对象的指针。

```cpp
FutureResult<std::unique_ptr<MATLABEngine>> matlabFuture = startMATLABAsync();
...
std::unique_ptr<MATLABEngine> matlabPtr = matlabFuture.get();
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::startMATLAB`

#### 主题

- "指定启动选项"

### matlab::engine::terminateEngineClient

在运行时释放引擎资源。

#### 描述

```cpp
void matlab::engine::terminateEngineClient()
```

当您在应用程序中不再需要 MATLAB 引擎时，在运行时释放所有 MATLAB 引擎资源。

> **注意** 调用 `terminateEngineClient` 后，程序无法启动新的 MATLAB 引擎或连接到共享的 MATLAB 会话。

#### 包含

命名空间：`matlab::engine`
包含 `MatlabEngine.hpp`

#### 示例

终止引擎会话以释放资源。

```cpp
// 启动 MATLAB 会话
std::unique_ptr<MATLABEngine> matlabPtr = startMATLAB();
...
// 终止 MATLAB 会话
matlab::engine::terminateEngineClient();
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::startMATLAB`

### matlab::engine::WorkspaceType

MATLAB 工作区的类型。

#### 描述

`matlab::engine::WorkspaceType` 枚举类指定用于传递变量或从中获取变量的 MATLAB 工作区。

| 枚举值 | 描述 |
| :--- | :--- |
| `BASE` | 作用域限定在 MATLAB 基础工作区（命令行和非函数脚本）的变量。 |
| `GLOBAL` | 作用域限定在 MATLAB 全局工作区（命令行、函数和脚本）的变量。 |

MATLAB 按工作区限定变量的作用域。作用域限定在基础工作区的变量必须作为参数传递给函数。作用域限定在全局工作区的变量可以被任何将特定变量名定义为全局的函数访问。

#### 类详情

命名空间：`matlab::engine`
包含 `MatlabEngine.hpp`

#### 示例

此示例：

- 连接到共享的 MATLAB 会话。
- 创建一个包含 `double` 类型数值的 `matlab::data::Array`。
- 将该数组放入 MATLAB 全局工作区。

```cpp
#include "MatlabDataArray.hpp"
#include "MatlabEngine.hpp"
#include <iostream>

static void putGlobalVar() {

    using namespace matlab::engine;

    // 连接到作为以下命令启动的命名共享 MATLAB 会话：
    // matlab -r "matlab.engine.shareEngine('myMatlabEngine')"
    String session(u"myMatlabEngine");
    std::unique_ptr<MATLABEngine> matlabPtr = connectMATLAB(session);

    // 创建 matlab 数据数组工厂
    matlab::data::ArrayFactory factory;

    // 创建数据变量
    matlab::data::Array data = factory.createArray<double>
        ({ 1, 5 }, { 4.0, 11.0, 4.7, 36.2, 72.3 });

    // 将数据变量放入 MATLAB 全局工作区
    matlabPtr->setVariable(u"data", data, WorkspaceType::GLOBAL);
}
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::MATLABEngine` | `matlab::data::ArrayFactory`

#### 主题

- "从 C++ 向 MATLAB 传递变量"
- "从 MATLAB 向 C++ 传递变量"

### matlab::engine::String

定义 UTF-16 字符串。

#### 描述

`std::basic_string<char16_t>` 的类型定义。

#### 示例

此示例定义了一个包含共享 MATLAB 会话名称的变量。将此字符串传递给 `matlab::engine::connectMATLAB` 函数以连接到命名会话。

```cpp
matlab::engine::String session(u"myMatlabEngine");
std::unique_ptr<MATLABEngine> matlabPtr = connectMATLAB(session);
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::convertUTF8StringToUTF16String` |
`matlab::engine::convertUTF16StringToUTF8String`

#### 主题

- "从 C++ 调用 MATLAB"
- "将 C++ 连接到正在运行的 MATLAB 会话"

### matlab::engine::StreamBuffer

定义流缓冲区。

#### 描述

`std::basic_streambuf<char16_t>` 的类型定义。

#### 示例

此示例定义字符串缓冲区，用于返回 `MATLABEngine::eval` 成员函数对 MATLAB 函数求值的结果。此函数使用一个派生自 `matlab::engine::StreamBuffer` 的缓冲区，将 MATLAB 的输出返回给 C++。

```cpp
#include "MatlabEngine.hpp"
#include "MatlabDataArray.hpp"
#include <iostream>

using namespace matlab::engine;
using SBuf = std::basic_stringbuf<char16_t>;

void printFromBuf(const std::shared_ptr<SBuf> buf)
{
    // 从 buf 获取文本
    auto text_ = buf->str();
    std::cout << "*" << convertUTF16StringToUTF8String(text_)
              << "*" << std::endl;
}

int main() {

    // 创建数组工厂
    matlab::data::ArrayFactory factory;

    // 连接到作为以下命令启动的命名共享 MATLAB 会话：
    // matlab -r "matlab.engine.shareEngine('myMatlabEngine')"
    String session(u"myMatlabEngine");
    std::unique_ptr<MATLABEngine> matlabPtr = connectMATLAB(session);

    auto outBuf = std::make_shared<SBuf>();
    auto errBuf = std::make_shared<SBuf>();

    matlabPtr->eval(u"matlab.engine.engineName", outBuf, errBuf);
    printFromBuf(outBuf);
    printFromBuf(errBuf);
    return 0;
}
```

#### 版本历史

在 R2017b 中引入。

#### 另请参阅

`matlab::engine::convertUTF16StringToUTF8String` | `matlab::engine::connectMATLAB`

#### 主题

- "将 MATLAB 命令窗口输出重定向到 C++"

### matlab::engine::SharedFutureResult

从异步操作中检索结果，作为共享未来对象

#### 描述

共享未来结果是一个对象，你可以用它来多次检索 MATLAB 函数或语句的结果。

#### 类详情

命名空间：matlab::engine
包含头文件：MatlabEngine.hpp

#### 构造函数摘要

使用以下异步函数之一创建 FutureResult 对象：

- matlab::engine::MATLABEngine 定义的异步成员函数。
- matlab::engine::startMATLABAsync、matlab::engine::connectMATLABAsync 和 matlab::engine::findMATLABAsync。

#### 方法摘要

##### 成员函数

"cancel"（第 1-161 页）取消 FutureResult 对象持有的操作。

| 委托给 std::shared_future 的成员函数 |
|---|
| operator=、get、valid、wait、wait_for、wait_until |

##### get 方法抛出的异常

| 异常 | 描述 |
|---|---|
| matlab::engine::EngineException | 无法启动或连接到 MATLAB 会话。 |
| matlab::engine::CancelException | 命令的执行被取消。 |
| matlab::engine::InterruptedException | 命令的评估被中断。 |
| matlab::engine::MATLABNotAvailableException | MATLAB 会话不可用。 |
| matlab::engine::MATLABSyntaxException | MATLAB 函数中存在语法错误。 |
| matlab::engine::MATLABExecutionException | 函数中出现 MATLAB 运行时错误。 |
| matlab::engine::TypeConversionException | 无法将 MATLAB 函数的结果转换为指定类型。 |

#### 方法详情

### cancel

```
bool FutureResult::cancel(bool allowInterrupt = true);
```

#### 描述

取消 MATLAB 函数或语句的评估。

请注意，你无法取消使用以下函数启动的异步启动、连接或查找操作：matlab::engine::startMATLABAsync、matlab::engine::connectMATLABAsync 或 matlab::engine::findMATLABAsync。

#### 参数

bool allowInterrupt 如果为 false，则在执行已经开始时不进行中断。

#### 返回值

| bool | 如果 MATLAB 命令可以被取消则为 True |
|---|---|

#### 示例

```
bool flag = future.cancel();
```

#### 异常

无

#### 版本历史

在 R2017b 中引入

#### 另请参阅

matlab::engine::FutureResult

#### 主题

"异步调用函数"

### com.mathworks.engine.MatlabEngine

使用 MATLAB 作为计算引擎的 Java 类

#### 描述

com.mathworks.engine.MatlabEngine 类使用一个 MATLAB 进程作为 Java® 的计算引擎。此类提供了 Java 语言和 MATLAB 之间的接口，使你能够从 Java 中评估 MATLAB 函数和语句。

#### 创建

MatlabEngine 类提供静态方法来启动 MATLAB 并同步或异步连接到共享 MATLAB 会话。只有这些静态方法可以实例化此类：

- "startMatlab"（第 1-174 页）—同步启动 MATLAB。
- "connectMatlab"（第 1-176 页）—同步连接到共享 MATLAB 会话。
- "startMatlabAsync"（第 1-175 页）—异步启动 MATLAB。
- "connectMatlabAsync"（第 1-177 页）—异步连接到共享 MATLAB 会话。

#### 不支持的启动选项

引擎不支持以下 MATLAB 启动选项：

- -h
- -help
- -?
- -n
- -e
- -softwareopengl
- -logfile

有关 MATLAB 启动选项的信息，请参阅"常用启动选项"。

#### 方法摘要

##### 静态方法

| 方法 | 描述 |
|---|---|
| "startMatlab"（第 1-174 页） | 同步启动 MATLAB。 |
| "startMatlabAsync"（第 1-175 页） | 异步启动 MATLAB。 |
| "findMatlab"（第 1-176 页） | 同步查找本地计算机上的所有共享 MATLAB 会话。 |
| "findMatlabAsync"（第 1-176 页） | 异步查找本地计算机上的所有共享 MATLAB 会话。 |
| "connectMatlab"（第 1-176 页） | 同步连接到本地计算机上的共享 MATLAB 会话。 |
| "connectMatlabAsync"（第 1-177 页） | 异步连接到本地计算机上的共享 MATLAB 会话。 |
| "getCurrentMatlab"（第 1-177 页） | 从 MATLAB 环境调用时，连接到当前 MATLAB 会话。 |

##### 成员变量

NULL_WRITER 使用一个忽略 MATLAB 命令窗口内容的写入器。

##### 成员函数

- "feval"（第 1-178 页）同步评估带有输入参数的 MATLAB 函数。
- "fevalAsync"（第 1-179 页）异步评估带有输入参数的 MATLAB 函数。
- "eval"（第 1-180 页）同步将 MATLAB 语句作为字符串进行评估。
- "evalAsync"（第 1-181 页）异步将 MATLAB 语句作为字符串进行评估。
- "getVariable"（第 1-182 页）同步从 MATLAB 基础工作区获取变量。
- "getVariableAsync"（第 1-182 页）异步从 MATLAB 基础工作区获取变量。
- "putVariable"（第 1-183 页）同步将变量放入 MATLAB 基础工作区。
- "putVariableAsync"（第 1-183 页）异步将变量放入 MATLAB 基础工作区。
- "disconnect"（第 1-184 页）同步断开与当前 MATLAB 会话的连接。
- "disconnectAsync"（第 1-184 页）异步断开与当前 MATLAB 会话的连接。
- "quit"（第 1-185 页）同步强制关闭当前 MATLAB 会话。
- "quitAsync"（第 1-185 页）异步强制关闭当前 MATLAB 会话，不等待终止。
- "close"（第 1-185 页）断开或终止当前 MATLAB 会话。

#### 方法详情

##### startMatlab

```
static MatlabEngine startMatlab(String[] options)
static MatlabEngine startMatlab()
```

#### 描述

同步启动 MATLAB。

#### 参数

| String[] options | 用于启动 MATLAB 引擎的启动选项。你可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-173 页"不支持的启动选项"中列出的选项除外。有关选项列表，请参阅特定平台的命令 matlab (Windows)、matlab (macOS) 或 matlab (Linux)。 |
|---|---|

#### 返回值

MatlabEngine 的实例

###### 抛出异常

| com.mathworks.engine.EngineException | MATLAB 启动失败。 |
|---|---|

#### 示例

```
String[] options = {"-noFigureWindows", "-r", "cd H:"};
MatlabEngine eng = MatlabEngine.startMatlab(options);
```

#### 另请参阅

"从 Java 启动和关闭 MATLAB 会话"

##### startMatlabAsync

```
static Future<MatlabEngine> startMatlabAsync(String[] options)
static Future<MatlabEngine> startMatlabAsync()
```

#### 描述

异步启动 MATLAB。一旦 MATLAB 启动，你就无法取消该方法。

#### 参数

| String[] options | 用于启动 MATLAB 引擎的启动选项。你可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-173 页"不支持的启动选项"中列出的选项除外。有关选项列表，请参阅特定平台的命令 matlab (Windows)、matlab (macOS) 或 matlab (Linux)。 |
|---|---|

#### 返回值

Future<MatlabEngine> 的实例

#### 示例

```
Future<MatlabEngine> future = MatlabEngine.startMatlabAsync();
```

#### 另请参阅

"从 Java 启动和关闭 MATLAB 会话"

##### findMatlab

```
static String[] findMatlab()
```

#### 描述

同步查找本地计算机上的所有共享 MATLAB 会话。

#### 返回值

一个包含本地计算机上所有共享 MATLAB 会话名称的数组，如果本地计算机上没有可用的共享 MATLAB 会话，则返回一个空向量。

###### 抛出异常

| com.mathworks.engine.EngineException | 在搜索 MATLAB 会话期间发生失败。 |
|---|---|

#### 示例

```
String[] engines = MatlabEngine.findMatlab();
```

#### 另请参阅

"将 Java 连接到正在运行的 MATLAB 会话"

##### findMatlabAsync

```
static Future<String[]> findMatlabAsync()
```

#### 描述

异步查找本地计算机上的所有共享 MATLAB 会话。

#### 返回值

Future<String[]> 的实例

#### 示例

```
Future<String[]> future = MatlabEngine.findMatlabAsync();
```

#### 另请参阅

"将 Java 连接到正在运行的 MATLAB 会话"

##### connectMatlab

```
static MatlabEngine connectMatlab(String name)
static MatlabEngine connectMatlab()
```

#### 描述

同步连接到本地计算机上的共享 MATLAB 会话。

- 如果你指定了共享 MATLAB 会话的名称，但引擎找不到具有该名称的会话，引擎将抛出异常。
- 如果你未指定名称且没有可用的共享 MATLAB 会话，引擎将使用默认选项启动一个新的共享 MATLAB 会话。

如果您未指定名称且有可用的共享 MATLAB 会话，引擎将连接到第一个可用的会话。

若要从 MATLAB 环境中调用时连接到当前 MATLAB 会话，请改用 `getCurrentMatlab`。

#### 参数

| String name | 共享 MATLAB 会话的名称。使用第 1-176 页的 "findMatlab" 获取共享 MATLAB 会话的名称。 |

#### 返回值

`MatlabEngine` 的一个实例

#### 异常

| com.mathworks.engine.EngineException | MATLAB 启动或连接失败。 |

#### 示例

```
MatlabEngine engine = MatlabEngine.connectMatlab();
```

#### 另请参阅

"将 Java 连接到正在运行的 MATLAB 会话"

##### connectMatlabAsync

```
static Future<MatlabEngine> connectMatlabAsync(String name)
static Future<MatlabEngine> connectMatlabAsync
```

#### 描述

异步连接到本地计算机上的共享 MATLAB 会话。其行为与 `connectMatlab` 相同，只是机制是异步的。一旦与 MATLAB 建立连接，您就无法取消该方法。

#### 参数

String name 共享 MATLAB 会话的名称。

#### 返回值

`Future<MatlabEngine>` 的一个实例

#### 示例

```
Future<MatlabEngine> future = MatlabEngine.connectMatlabAsync();
```

#### 另请参阅

"将 Java 连接到正在运行的 MATLAB 会话"

##### getCurrentMatlab

```
static MatlabEngine getCurrentMatlab()
```

## 1 API 参考

**描述**

从 R2021b 开始，当从 MATLAB 环境中调用时，连接到当前 MATLAB 会话。

若要从引擎应用程序调用时连接到 MATLAB 会话，请使用 `connectMatlab`。

**返回值**

`MatlabEngine` 的一个实例

**异常**

```
com.mathworks.engine.EngineException 不支持从用户线程调用。
```

**示例**

`MatlabEngine engine = MatlabEngine.getCurrentMatlab();`

**另请参阅**

"从 Java 回调到 MATLAB"

##### feval

```
<T> T feval(int nlhs, String func, Writer output, Writer error, Object... args)
<T> T feval(int nlhs, String func, Object... args)
<T> T feval(String func, Writer output, Writer error, Object... args)
<T> T feval(String func, Object... args)
```

**描述**

同步执行带有输入参数的 MATLAB 函数。

**参数**

| 参数 | 描述 |
| :--- | :--- |
| `String func` | 要执行的 MATLAB 函数或脚本的名称。 |
| `int nlhs` | 预期的输出数量。默认值为 1。<br><br>如果 nlhs 大于 1，则返回类型 T 必须是 `<Object[]>`。<br><br>如果 nlhs 为 0，则返回类型 T 必须是 `<Void>` 或 `<?>`。<br><br>如果 nlhs 为 1，则返回类型 T 可以是预期类型，如果类型未知，则可以是 `<Object>`。 |
| `Writer output` | 用于存储 MATLAB 函数标准输出的流。如果您未指定写入器，输出将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的输出。 |
| `Writer error` | 用于存储 MATLAB 函数标准错误的流。如果您未指定写入器，错误消息将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的错误消息。 |
| `Object... args` | 传递给 MATLAB 函数的参数。 |

#### 返回值

执行 MATLAB 函数的结果

#### 异常

| java.util.concurrent.CancellationException | MATLAB 函数的执行被取消。 |
| java.lang.InterruptedException | MATLAB 函数的执行被中断。 |
| java.lang.IllegalStateException | MATLAB 会话不可用。 |
| com.mathworks.engine.MatlabExecutionException | 函数中存在 MATLAB 运行时错误。 |
| com.mathworks.engine.UnsupportedTypeException | 存在不支持的数据类型。 |
| com.mathworks.engine.MatlabSyntaxException | MATLAB 函数中存在语法错误。 |

#### 示例

```
double result = engine.feval("sqrt", 4);
```

#### 另请参阅

"从 Java 执行 MATLAB 函数"

##### fevalAsync

```
<T> Future<T> fevalAsync(int nlhs, String func, Writer output, Writer error, Object... args)

<T> Future<T> fevalAsync(int nlhs, String func, Object... args)

<T> Future<T> fevalAsync(String func, Writer output, Writer error, Object... args)

<T> Future<T> fevalAsync(String func, Object... args)
```

#### 描述

异步执行带有输入参数的 MATLAB 函数。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `String func` | 要执行的 MATLAB 函数或脚本的名称。 |
| `int nlhs` | 预期的输出数量。默认值为 1。<br><br>如果 nlhs 大于 1，则返回类型 T 必须是 `<Object[]>`。<br><br>如果 nlhs 为 0，则返回类型 T 必须是 `<Void>` 或 `<?>`。<br><br>如果 nlhs 为 1，则返回类型 T 可以是预期类型，如果类型未知，则可以是 `<Object>`。 |
| `Writer output` | 用于存储 MATLAB 函数标准输出的流。如果您未指定写入器，输出将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的输出。 |
| `Writer error` | 用于存储 MATLAB 函数标准错误的流。如果您未指定写入器，错误消息将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的错误消息。 |
| `Object... args` | 传递给 MATLAB 函数的参数。 |

**返回值**

`Future<T>` 的一个实例

**异常**

```
java.lang.IllegalStateException  MATLAB 会话不可用。
```

**示例**

`Future<Double> future = engine.fevalAsync("sqrt", 4);`

**另请参阅**

"从 Java 执行 MATLAB 函数"

##### eval

```
void eval(String command, Writer output, Writer error)

void eval(String command)
```

**描述**

同步将 MATLAB 语句作为字符串执行。

**参数**

| 参数 | 描述 |
| :--- | :--- |
| `String command` | 要执行的 MATLAB 语句。 |
| `Writer output` | 用于存储 MATLAB 语句标准输出的流。如果您未指定写入器，输出将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的输出。 |
| `Writer error` | 用于存储 MATLAB 语句标准错误的流。如果您未指定写入器，错误消息将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的错误消息。 |

#### 异常

| java.util.concurrent.CancellationException | MATLAB 函数的执行被取消。 |
| java.lang.InterruptedException | MATLAB 函数的执行被中断。 |
| java.lang.IllegalStateException | MATLAB 会话不可用。 |
| com.mathworks.engine.MatlabExecutionException | MATLAB 语句在运行时存在错误。 |
| com.mathworks.engine.MatlabSyntaxException | MATLAB 语句中存在语法错误。 |

#### 示例

```
engine.eval("result = sqrt(4)");
```

#### 另请参阅

"从 Java 执行 MATLAB 语句"

##### evalAsync

```
Future<Void> evalAsync(String command, Writer output, Writer error)
Future<Void> evalAsync(String command)
```

#### 描述

异步将 MATLAB 语句作为字符串执行。

#### 参数

| 参数 | 描述 |
| :--- | :--- |
| `String command` | 要执行的 MATLAB 语句。 |
| `Writer output` | 用于存储 MATLAB 语句标准输出的流。如果您未指定写入器，输出将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的输出。 |
| `Writer error` | 用于存储 MATLAB 语句标准错误的流。如果您未指定写入器，错误消息将写入命令窗口或终端。使用 `NULL_WRITER` 忽略 MATLAB 命令窗口的错误消息。 |

#### 返回值

Future<Void> 的一个实例

## 1 API 参考

**异常**

| java.lang.IllegalStateException | MATLAB 会话不可用。 |

**示例**

```
Future<Void> future = engine.evalAsync("sqrt(4)");
```

**另请参阅**

"从 Java 执行 MATLAB 语句"

##### getVariable

```
<T> T getVariable(String varName)
```

**描述**

同步从 MATLAB 基础工作区获取变量。

**参数**

| String varName | MATLAB 基础工作区中变量的名称。 |

**返回值**

从 MATLAB 基础工作区传递的变量

**异常**

| java.util.concurrent.CancellationException | 此函数的执行被取消。 |
| java.lang.InterruptedException | 此函数的执行被中断。 |
| java.lang.IllegalStateException | MATLAB 会话不可用。 |

**示例**

```
double myVar = engine.getVariable("myVar");
```

**另请参阅**

"将变量从 MATLAB 传递到 Java"

##### getVariableAsync

```
<T> Future<T> getVariableAsync(String varName)
```

**描述**

异步从 MATLAB 基础工作区获取变量。

**参数**

| String varName | MATLAB 基础工作区中变量的名称。 |

#### 返回值

`Future<T>` 的一个实例

#### 异常

```
java.lang.IllegalStateException MATLAB 会话不可用。
```

#### 示例

```
Future<Double> future = engine.getVariableAsync("myVar");
```

#### 另请参阅

“将变量从 MATLAB 传递到 Java”

##### putVariable

```
void putVariable(String varName, T varData)
```

#### 描述

将变量同步放入 MATLAB 基础工作区。

#### 参数

| String varName | 要在 MATLAB 基础工作区中创建的变量的名称。 |
| T varData | 要在 MATLAB 基础工作区中创建的变量的值。 |

#### 异常

```
java.util.concurrent.CancellationException 此函数的计算被取消。
java.lang.InterruptedException 此函数的计算被中断。
java.lang.IllegalStateException MATLAB 会话不可用。
```

#### 示例

```
engine.putVariable("myVar", 100);
```

#### 另请参阅

“将变量从 Java 传递到 MATLAB”

##### putVariableAsync

```
Future<Void> putVariableAsync(String varName, T varData)
```

#### 描述

将变量异步放入 MATLAB 基础工作区。

#### 参数

| String varName | 要在 MATLAB 基础工作区中创建的变量的名称。 |
| T varData | 要在 MATLAB 基础工作区中创建的变量的值。 |

#### 返回值

`Future<Void>` 的一个实例

#### 异常

| java.lang.IllegalStateException | MATLAB 会话不可用。 |

#### 示例

```
Future<Void> future = engine.putVariableAsync("myVar", 100);
```

#### 另请参阅

“将变量从 Java 传递到 MATLAB”

##### disconnect

```
void disconnect()
```

#### 描述

从当前 MATLAB 会话同步断开连接。

#### 异常

| com.mathworks.engine.EngineException | 无法断开当前 MATLAB 会话的连接。 |

#### 示例

```
engine.disconnect();
```

#### 另请参阅

“关闭 MATLAB 引擎会话”

##### disconnectAsync

```
Future<Void> disconnectAsync()
```

#### 描述

从当前 MATLAB 会话异步断开连接。

#### 示例

```
Future<Void> future = engine.disconnectAsync();
```

#### 另请参阅

“关闭 MATLAB 引擎会话”

##### quit

```
void quit()
```

#### 描述

同步强制关闭当前 MATLAB 会话。

#### 异常

```
com.mathworks.engine.EngineException 无法关闭当前 MATLAB 会话。
```

#### 示例

```
engine.quit();
```

#### 另请参阅

“关闭 MATLAB 引擎会话”

##### quitAsync

```
Future<Void> quitAsync()
```

#### 描述

异步强制关闭当前 MATLAB 会话，无需等待终止。

#### 返回值

`Future<Void>` 的一个实例

#### 示例

```
Future<Void> future = engine.quitAsync();
```

#### 另请参阅

“关闭 MATLAB 引擎会话”

##### close

```
void close()
```

#### 描述

MatlabEngine 提供了 `close()` 方法，以实现 `java.lang.AutoCloseable` 接口，适用于 MatlabEngine 对象。此 `close()` 方法使您能够使用 try-with-resources 语句，在语句结束时自动断开连接或终止 MATLAB 会话。

MatlabEngine 的 `close()` 方法会根据上下文断开连接或终止当前 MATLAB 会话。

- 如果 Java 进程以默认的非共享会话启动 MATLAB 会话，`close()` 会终止 MATLAB。
- 如果 MATLAB 会话是共享会话，`close()` 会从此 Java 进程断开与 MATLAB 的连接。当没有其他连接时，MATLAB 将终止。

要强制关闭或断开当前 MATLAB 会话的连接，请显式调用 `MatlabEngine.quit()`、`MatlabEngine.disconnect()` 或其异步对应方法。

#### 示例

```
engine.close();
```

#### 另请参阅

“关闭 MATLAB 引擎会话”

#### 版本历史记录

**在 R2016b 中引入**

**R2021b：从 MATLAB 调用的 Java 程序中调用 MATLAB**

Java 开发人员可以使用 `getCurrentMatlab` 方法从 Java 回调到 MATLAB。在应用程序中整合此方法允许 MATLAB 用户调用您的 Java 程序中的功能。

**R2020b：函数执行后显示文本输出**

*在 R2020b 中行为发生更改*

在 R2020b 之前，`eval`、`evalAsync`、`feval` 和 `fevalAsync` 方法在 MATLAB 函数评估期间持续将文本写入 Java Writer 类对象。对于 R2020b 及更高版本，这些方法在函数评估后将文本写入输出对象。

#### 另请参阅

```
matlab.engine.shareEngine | matlab.engine.engineName | matlab.engine.isEngineShared
```

#### 主题

- “构建 Java 引擎程序”
- “从 Java 启动和关闭 MATLAB 会话”
- “指定启动选项”

### com.mathworks.matlab.types.Complex

用于在 MATLAB 和 Java 之间传递复数数据的 Java 类

#### 描述

Complex 类为 MATLAB 复数数组提供 Java 支持。使用此类将复数数据传递给 MATLAB。MATLAB 引擎将复数数据作为 Complex 的实例传递给 Java。

所有 MATLAB 数值类型在 Java 中都转换为 double。

#### 字段摘要

double real
复数数据的实部
double imag
复数数据的虚部

#### 创建

Complex(double real, double imag) 使用指定的实部和虚部值构造一个 Complex 实例。

#### 示例

##### 将复数变量传递给 MATLAB 函数

```
import com.mathworks.engine.MatlabEngine

MatlabEngine engine = MatlabEngine.startMatlab();
Complex c = new Complex(2,3);
Complex cj = engine.feval("conj",c);
```

#### 版本历史记录

在 R2016b 中引入

#### 另请参阅

com.mathworks.matlab.types.Struct | com.mathworks.matlab.types.HandleObject | com.mathworks.matlab.types.CellStr

#### 主题

“在 Java 中使用复数变量”

### com.mathworks.matlab.types.HandleObject

用于表示 MATLAB 句柄对象的抽象 Java 类

#### 描述

Java 将从 MATLAB 传递的句柄对象表示为 HandleObject 类的实例。当将句柄对象传回 MATLAB 时，Java 传递对 HandleObject 实例的引用。此引用可以是数组或标量，具体取决于从 MATLAB 传递给 Java 的原始句柄对象。

#### 创建

您无法在 Java 中构造 HandleObject。您只能将句柄对象传递给创建它的 MATLAB 会话。

#### 示例

##### 从 MATLAB 获取句柄对象

此示例启动一个共享 MATLAB 会话，并在 MATLAB 工作区中创建一个 `containers.Map` 对象。在 MATLAB 工作区中评估的语句返回一个引用 Map 对象的句柄变量。

引擎的 `getVariable` 函数将 MATLAB 句柄变量作为 HandleObject 实例返回。此实例用于调用 MATLAB 的 `keys` 函数以获取 Map 键。

```
import com.mathworks.engine.MatlabEngine;
import com.mathworks.matlab.types.*;

MatlabEngine engine = MatlabEngine.startMatlab();
engine.eval("cm = containers.Map({'id','name'},{11,'mw'});");
HandleObject handle = engine.getVariable("cm");
String[] cells = engine.feval("keys", handle);
```

#### 版本历史记录

在 R2016b 中引入

#### 另请参阅

com.mathworks.matlab.types.Complex | com.mathworks.matlab.types.Struct | com.mathworks.matlab.types.CellStr

#### 主题

“在 Java 中使用 MATLAB 句柄对象”

### com.mathworks.matlab.types.Struct

用于在 MATLAB 和 Java 之间传递 MATLAB 结构体的 Java 类

#### 描述

Struct 类为在 MATLAB 和 Java 之间以 MATLAB 结构体形式传递数据提供支持。Struct 类实现了 `java.util.Map` 接口。

Struct 类被设计为不可变类型。尝试更改返回的 Struct 的映射、键或值会导致 `UnsupportedOperationException`。调用以下方法可能导致异常：`put()`、`putAll()`、`remove()`、`entrySet()`、`keySet()` 和 `values()`。

有关示例，请参阅“在 Java 中使用 MATLAB 结构体”。

#### 创建

Struct s = new Struct("field1",value1,"field2",value2, ...) 使用指定的字段名和值创建一个 Struct 实例。

#### 方法

##### 公共方法

| 方法 | 描述 |
|---|---|
| containsKey(Object key) | 如果此映射包含指定键的映射，则返回 true。 |
| containsValue(Object value) | 如果此映射将一个或多个键映射到指定值，则返回 true。 |
| entrySet() | 返回此映射中包含的映射的 Set 视图。 |
| equals(Object o) | 将指定对象与此映射进行相等性比较。 |
| get(Object key) | 返回指定键所映射的值，如果此映射不包含该键的映射，则返回 null。 |
| hashCode() | 返回此映射的哈希码值。 |
| isEmpty() | 如果此映射不包含键值映射，则返回 true。 |
| keySet() | 返回此映射中包含的键的 Set 视图。 |
| size() | 返回此映射中的键值映射数。 |
| values() | 返回此映射中包含的值的 Collection 视图。 |

#### 示例

##### 为 MATLAB 函数参数创建结构体

创建一个结构体并为其分配键和值。

```java
import com.mathworks.engine.*;
import com.mathworks.matlab.types.*;

class StructProperties {
    public static void main(String[] args) throws Exception {
        MatlabEngine eng = MatlabEngine.startMatlab();
        int[] y = {1,2,3,4,5};
        double[] color = {1.0,0.5,0.7};
        Struct s = new Struct("Color",color,"LineWidth",2);
        eng.feval("plot",y,s);
    }
}
```

#### 版本历史

在 R2016b 中引入

#### 另请参阅

com.mathworks.matlab.types.HandleObject | com.mathworks.matlab.types.Complex | com.mathworks.matlab.types.CellStr

#### 主题

"在 Java 中使用 MATLAB 结构体"

### com.mathworks.matlab.types.ValueObject

用于表示 MATLAB 值对象的抽象 Java 类

#### 描述

Java 将从 MATLAB 传递的值对象表示为 `ValueObject` 类的实例。

#### 创建

你无法在 Java 中构造 `ValueObject`。你只能将值对象传递给创建它的 MATLAB 会话。

#### 示例

##### 在 MATLAB 中创建多边形对象

创建一个多边形并调用 `numsides` 方法。

```java
import com.mathworks.engine.*;
import com.mathworks.matlab.types.*;

public class PassValueObject {
    public static void main(String[] args) throws Exception {
        MatlabEngine eng = MatlabEngine.startMatlab();

        // CREATE VALUE OBJECT pgon = polyshape([0 0 1 3], [0 3 3 0]);
        ValueObject pgon = eng.feval("polyshape", new int[]{0,0,1,3}, new int[]{0,3,3,0});

        // CALL METHOD res = numsides(pgon)
        ns = eng.feval("numsides", pgon);
        System.out.println("Number of sides: " + ns);
        eng.close();
    }
}
```

#### 版本历史

在 R2021a 中引入

### com.mathworks.matlab.types.CellStr

用于表示 MATLAB 字符向量元胞数组的 Java 类

#### 描述

`CellStr` 类提供了将数据从 Java 传递到 MATLAB 作为 MATLAB 字符向量元胞数组（在 MATLAB 中称为 cellstr，参见 `cellstr`）的支持。有些 MATLAB 函数需要字符向量元胞数组作为输入。要将参数从 Java 传递到需要 cellstr 输入的 MATLAB 函数，请使用 Java `CellStr` 类创建兼容的类型。

MATLAB cellstr 被映射到 Java String 数组。

#### 创建

`CellStr(Object stringArray)` 使用 String 或 String 数组创建一个 `CellStr`。String 数组可以有多个维度。

#### 方法

##### 公共方法

`Object getStringArray()`

获取用于创建 `CellStr` 的 String 或 String 数组。

`boolean equals(CellStr1,CellStr2)`

比较一个 `CellStr` 实例与另一个。如果两个 `CellStr` 实例包含的 String 或 String 数组相同，则它们相等。

#### 示例

##### 构造 CellStr

- 构造一个名为 `keySet` 的 `CellStr` 并将该变量放入 MATLAB 基础工作区。

```java
import com.mathworks.engine.*;
import com.mathworks.matlab.types.*;

class javaCellstr {
    public static void main(String[] args) throws Exception {
        MatlabEngine eng = MatlabEngine.startMatlab();
        CellStr keySet = new CellStr(new String[]{"Jan","Feb","Mar","Apr"});
        eng.putVariable("mapKeys",keySet);
        eng.close();
    }
}
```

##### 构造 CellStr 数组

- 创建一个 `CellStr` 数组并将其传递给 MATLAB `plot` 函数，以更改 MATLAB 生成的图形的外观。调用 MATLAB `print` 函数将图形导出为名为 `myPlot.jpg` 的 jpeg 文件。

```java
import com.mathworks.engine.*;
import com.mathworks.matlab.types.*;

class CellStrArray {
    public static void main(String[] args) throws Exception {
        MatlabEngine eng = MatlabEngine.startMatlab();
        String[][] strArray = new String[2][2];
        strArray[0][0] = "MarkerFaceColor";
        strArray[0][1] = "MarkerEdgeColor";
        strArray[1][0] = "green";
        strArray[1][1] = "red";
        CellStr markerCellStr = new CellStr(strArray);
        eng.putVariable("M", markerCellStr);
        eng.eval("plot(1:10,'--bs',M{:})");
        eng.eval("print('myPlot','-djpeg')");
        eng.close();
    }
}
```

#### 版本历史

在 R2016b 中引入

#### 另请参阅

com.mathworks.matlab.types.Complex | com.mathworks.matlab.types.Struct | com.mathworks.matlab.types.HandleObject

#### 主题

"将 Java CellStr 传递给 MATLAB"

### engClose (C)

退出 MATLAB 引擎会话

#### C 语法

```c
#include "engine.h"
int engClose(Engine *ep);
```

#### 描述

向 MATLAB 引擎会话发送退出命令并关闭连接。成功返回 0，失败返回 1。可能的失败包括尝试终止已经终止的 MATLAB 引擎会话。

#### 输入参数

**ep — 引擎指针**
`Engine *`

引擎指针，指定为 `Engine *`。

#### 示例

参见 `matlabroot`/extern/examples/eng_mat 中的这些示例：

- `engdemo.c` 是 UNIX® 操作系统上的 C 示例。
- `engwindemo.c` 是 Microsoft® Windows® 操作系统上的 C 示例。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

engOpen

### engEvalString (C)

计算字符串中的表达式

#### C 语法

```c
#include "engine.h"
int engEvalString(Engine *ep, const char *string);
```

#### 描述

`engEvalString` 计算字符串中包含的表达式，该表达式针对之前由 `engOpen` 启动的 MATLAB 引擎会话 `ep`。

##### UNIX 操作系统

在 UNIX 系统上，`engEvalString` 通过写入连接到 MATLAB stdin 进程的管道向 MATLAB 工作区发送命令。MATLAB 从 stdout 读回命令产生的任何通常显示在屏幕上的输出，并将其放入由 `engOutputBuffer` 定义的缓冲区中。

要在 C 中关闭输出缓冲，请使用：

```c
engOutputBuffer(ep, NULL, 0);
```

##### Microsoft Windows 操作系统

在 Windows 系统上，`engEvalString` 使用组件对象模型 (COM) 接口与 MATLAB 通信。

#### 输入参数

**ep — 引擎指针**
`Engine *`

引擎指针，指定为 `Engine *`。

**string — 要计算的表达式**
`const char *`

要计算的表达式，指定为 `const char *`。

#### 输出参数

**status — 状态**
`int`

状态，作为 `int` 返回。如果引擎会话不再运行或引擎指针无效或为 `NULL`，则函数返回 1。否则，即使 MATLAB 引擎会话无法计算命令，也返回 0。

#### 示例

参见 `matlabroot`/extern/examples/eng_mat 中的这些示例：

- `engdemo.c` 是 UNIX 操作系统上的 C 示例。
- `engwindemo.c` 是 Microsoft Windows 操作系统上的 C 示例。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

engOpen | engOutputBuffer

### engGetVariable (C)

从 MATLAB 引擎工作区复制变量

#### C 语法

```c
#include "engine.h"
mxArray *engGetVariable(Engine *ep, const char *name);
```

#### 描述

`engGetVariable` 从与 `ep` 关联的 MATLAB 引擎会话中读取命名的 `mxArray`。

传输数据的大小限制为 2 GB。

使用 `mxDestroyArray` 在完成使用此例程创建的 `mxArray` 后销毁它。

#### 输入参数

**ep — 引擎指针**
`Engine *`

引擎指针，指定为 `Engine *`。

**name — mxArray 的名称**
`const char *`

要从 MATLAB 工作区获取的 `mxArray` 的名称，指定为 `const char *`。

#### 输出参数

**ptr — mxArray 指针**
`mxArray * | NULL`

指向新分配的 `mxArray` 结构的指针，作为 `mxArray *` 返回。如果尝试失败，则返回 `NULL`。如果命名的变量不存在，`engGetVariable` 将失败。

#### 示例

参见 `matlabroot/extern/examples/eng_mat` 中的这些示例：

- `engdemo.c` 是 UNIX 操作系统上的 C 示例。
- `engwindemo.c` 是 Microsoft Windows 操作系统上的 C 示例。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

engPutVariable | mxDestroyArray

### engGetVisible (C)

确定 MATLAB 引擎会话的可见性

#### C 语法

```c
#include "engine.h"
int engGetVisible(Engine *ep, bool *value);
```

#### 参数

ep
    引擎指针
value
    从 `engGetVisible` 返回的值的指针

#### 返回值

**仅限 Microsoft Windows 操作系统**

成功返回 0，否则返回 1。

#### 描述

`engGetVisible` 返回 MATLAB 引擎会话 `ep` 的当前可见性设置。可见的引擎会话在 Windows 桌面上的窗口中运行，从而使引擎可用于用户交互。MATLAB 会从桌面上移除不可见的会话。

#### 示例

以下代码打开引擎会话 `ep` 并禁用其可见性。

```c
Engine *ep;
bool vis;

ep = engOpen(NULL);
engSetVisible(ep, 0);
```

要确定当前的可见性设置，请使用：

```c
engGetVisible(ep, &vis);
```

#### 另请参阅

engSetVisible

### Engine (C)

MATLAB 引擎的类型

#### 描述

指向 MATLAB 引擎对象的句柄。

Engine 是一个 C 语言不透明类型。

你可以通过编写使用 MATLAB 引擎库的 C 程序，将 MATLAB 作为计算引擎来调用。Engine 是你的程序与独立的 MATLAB 引擎进程之间的链接。

包含此类型的头文件是：

```c
#include "engine.h"
```

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的这些示例：

- `engdemo.c` 展示了如何从 C 程序中调用 MATLAB 引擎函数。
- `engwindemo.c` 展示了如何从 Windows 系统的 C 程序中调用 MATLAB 引擎函数。
- `fengdemo.F` 展示了如何从 Fortran 程序中调用 MATLAB 引擎函数。

#### 另请参阅

`engOpen`

### engOpen (C)

启动 MATLAB 引擎会话

#### C 语法

```c
#include "engine.h"
Engine *engOpen(const char *startcmd);
```

#### 描述

`engOpen` 启动一个 MATLAB 进程，以便将 MATLAB 用作计算引擎。

##### Windows 平台

`engOpen` 在没有桌面的情况下启动 MATLAB。

该函数打开一个与 MATLAB 的 COM 通道。你在安装期间注册的 MATLAB 软件将启动。如果你在安装期间没有注册，请参阅“将 MATLAB 注册为 COM 服务器”。

##### UNIX 平台

在 UNIX 系统上，`engOpen`：

1.  创建两个管道。
2.  派生一个新进程。设置管道以将 MATLAB（父进程）软件的 *stdin* 和 *stdout* 传递到引擎程序（子进程）中的两个文件描述符。
3.  执行命令以运行 MATLAB 软件（rsh 用于远程执行）。

#### 输入参数

**startcmd — MATLAB 启动命令**
`const char * | NULL`

MATLAB 启动命令，指定为 `const char *`。

在 Windows 系统上，`startcmd` 字符串必须为 NULL。

在 UNIX 系统上：

-   如果 `startcmd` 为 NULL 或空字符串，则 `engOpen` 使用命令 `matlab` 在当前主机上启动 MATLAB 进程。如果 `startcmd` 是主机名，则 `engOpen` 通过将指定的主机名字符串嵌入更大的字符串中，在指定主机上启动 MATLAB 进程：
    
    "rsh hostname "/bin/csh -c 'setenv DISPLAY\n      hostname:0; matlab'""
    
-   如果 `startcmd` 是任何其他字符串（包含空格或非字母数字字符），则 MATLAB 将按字面意思执行该字符串。

#### 输出参数

**ptr — MATLAB 引擎句柄**
`Engine * | NULL`

MATLAB 引擎句柄，指定为 `Engine *`。如果打开失败，则返回 `NULL`。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的这些示例：

-   `engdemo.c` 用于 UNIX 操作系统上的 C 示例。
-   `engwindemo.c` 用于 Microsoft Windows 操作系统上的 C 示例。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

**主题**
“无法启动 MATLAB 引擎”

### engOpenSingleUse (C)

启动用于单次、非共享使用的 MATLAB 引擎会话

#### C 语法

```c
#include "engine.h"
Engine *engOpenSingleUse(const char *startcmd, void *dcom,
    int *retstatus);
```

#### 参数

**startcmd**
    启动 MATLAB 进程的字符串。在 Microsoft Windows 系统上，`startcmd` 字符串必须为 NULL。

**dcom**
    保留供将来使用；必须为 NULL。

**retstatus**
    返回状态；可能的失败原因。

#### 返回值

**仅限 Microsoft Windows 操作系统**

指向引擎句柄的指针，如果打开失败则为 NULL。

**UNIX 操作系统**

在 UNIX 系统上不受支持。

#### 描述

此例程允许你启动多个使用 MATLAB 作为计算引擎的 MATLAB 进程。

`engOpenSingleUse` 启动一个 MATLAB 进程，建立连接，并返回一个唯一的引擎标识符，如果打开失败则返回 NULL。每次调用 `engOpenSingleUse` 都会启动一个新的 MATLAB 进程。

`engOpenSingleUse` 打开一个与 MATLAB 的 COM 通道。这将启动你在安装期间注册的 MATLAB 软件。如果你在安装期间没有注册，请在 MATLAB 提示符下输入以下命令：

`!matlab -regserver`

`engOpenSingleUse` 允许引擎服务器的单次使用实例。`engOpenSingleUse` 与 `engOpen` 不同，后者允许多个应用程序使用同一个引擎服务器。

有关更多详细信息，请参阅“MATLAB COM 集成”。

### engOutputBuffer (C)

指定用于 MATLAB 输出的缓冲区

#### C 语法

```c
#include "engine.h"
int engOutputBuffer(Engine *ep, char *p, int n);
```

#### 描述

`engOutputBuffer` 为 `engEvalString` 定义一个字符缓冲区，以返回通常出现在屏幕上的任何输出。如果你传递给它一个 NULL 引擎指针，则返回 1。否则，返回 0。

`engEvalString` 的默认行为是丢弃其执行的命令引起的任何标准输出。使用非零长度的缓冲区调用 `engOutputBuffer` 会告诉任何后续的 `engEvalString` 调用将输出保存在 `p` 指向的字符缓冲区中。

要在 C 中关闭输出缓冲，请使用：

```c
engOutputBuffer(ep, NULL, 0);
```

> **注意** `engEvalString` 返回的缓冲区不是以 NULL 结尾的。

#### 输入参数

**ep — 指向引擎的指针**
`Engine *`

指向引擎的指针，指定为 `Engine *`。

**p — 指向字符缓冲区的指针**
`char *`

指向字符缓冲区的指针，指定为 `char *`。

**n — 缓冲区长度**
`int`

缓冲区长度，指定为 `int`。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的这些示例：

-   `engdemo.c` 用于 UNIX 操作系统上的 C 示例。
-   `engwindemo.c` 用于 Microsoft Windows 操作系统上的 C 示例。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`engOpen` | `engEvalString`

### engPutVariable (C)

将变量放入 MATLAB 引擎工作区

#### C 语法

```c
#include "engine.h"
int engPutVariable(Engine *ep, const char *name, const mxArray *pm);
```

#### 描述

`engPutVariable` 将 mxArray `pm` 写入引擎 `ep`，并赋予其变量名 `name`。成功返回 0，发生错误返回 1。

如果 mxArray 在工作区中不存在，该函数将创建它。如果工作区中存在同名的 mxArray，该函数将用新的 mxArray 替换现有的 mxArray。

传输的数据大小限制为 2 GB。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 `i`、`j`、`mode`、`char`、`size` 或 `path`。要确定特定名称是否与 MATLAB 函数关联，请使用 `which` 函数。

引擎应用程序拥有原始 mxArray 并负责释放其内存。虽然 `engPutVariable` 函数将 mxArray 的副本发送到 MATLAB 工作区，但引擎应用程序无需考虑或释放副本的内存。

#### 输入参数

**ep — 指向引擎的指针**
`Engine *`

指向引擎的指针，指定为 `Engine *`。

**name — mxArray 的名称**
`const char *`

MATLAB 工作区中 mxArray 的名称，指定为 `const char *`。

**pm — 指向 mxArray 的指针**
`const mxArray *`

指向 mxArray 的指针，指定为 `const mxArray *`。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的这些示例：

-   `engdemo.c` 用于 UNIX 操作系统上的 C 示例。
-   `engwindemo.c` 用于 Microsoft Windows 操作系统上的 C 示例。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`engGetVariable`

### engSetVisible (C)

显示或隐藏 MATLAB 引擎会话

#### C 语法

```c
#include "engine.h"
int engSetVisible(Engine *ep, bool value);
```

#### 参数

**ep**
    引擎指针
**value**
    要设置的 Visible 属性的值。将 value 设置为 1 使引擎窗口可见，设置为 0 使其不可见。

#### 返回值

**仅限 Microsoft Windows 操作系统**

成功返回 0，否则返回 1。

#### 描述

`engSetVisible` 使 MATLAB 引擎会话 `ep` 的窗口在 Windows 桌面上可见或不可见。你可以使用此函数来启用或禁用与 MATLAB 引擎会话的用户交互。

#### 示例

以下代码打开引擎会话 `ep` 并禁用其可见性。

```c
Engine *ep;
bool vis;

ep = engOpen(NULL);
engSetVisible(ep, 0);
```

要确定当前可见性设置，请使用：

```c
engGetVisible(ep, &vis);
```

#### 另请参阅

`engGetVisible`

### engClose (Fortran)

退出 MATLAB 引擎会话

#### Fortran 语法

```fortran
#include "engine.h"
integer*4 engClose(ep)
mwPointer ep
```

#### 描述

向 MATLAB 引擎会话发送退出命令并关闭连接。成功返回 0，失败返回 1。可能的失败情况包括尝试终止一个已经终止的 MATLAB 引擎会话。

#### 输入参数

**ep — 引擎指针**
`mwPointer`

引擎指针，指定为 mwPointer。

#### 示例

参见 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- fengdemo.F 提供了一个 Fortran 示例。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

engOpen

### engEvalString (Fortran)

计算字符串中的表达式

#### Fortran 语法

```fortran
#include "engine.h"
integer*4 engEvalString(ep, string)
mwPointer ep
character*(*) string
```

#### 描述

engEvalString 计算由 `string` 包含的表达式，该表达式针对先前由 engOpen 启动的 MATLAB 引擎会话 `ep`。

##### UNIX 操作系统

在 UNIX 系统上，engEvalString 通过写入连接到 MATLAB `stdin` 进程的管道来向 MATLAB 工作区发送命令。MATLAB 从 `stdout` 读回命令产生的任何通常显示在屏幕上的输出，并将其放入由 engOutputBuffer 定义的缓冲区中。

要在 Fortran 中关闭输出缓冲，请使用：

```fortran
engOutputBuffer(ep, '')
```

##### Microsoft Windows 操作系统

在 Windows 系统上，engEvalString 使用组件对象模型 (COM) 接口与 MATLAB 通信。

#### 输入参数

**ep — 引擎指针**
`mwPointer`

引擎指针，指定为 `mwPointer`。

**string — 要计算的表达式**
`character*(*)`

要计算的表达式，指定为 `character*(*)`。

#### 输出参数

**status — 状态**
`integer*4`

状态，以 `integer*4` 形式返回。如果引擎会话不再运行或引擎指针无效或为 NULL，则函数返回 1。否则，即使 MATLAB 引擎会话无法计算命令，也返回 0。

#### 示例

参见 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- fengdemo.F 提供了一个 Fortran 示例。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

engOpen | engOutputBuffer

### engGetVariable (Fortran)

从 MATLAB 引擎工作区复制变量

#### Fortran 语法

```fortran
#include "engine.h"
mwPointer engGetVariable(ep, name)
mwPointer ep
character*(*) name
```

#### 描述

engGetVariable 从与 ep 关联的 MATLAB 引擎会话中读取命名的 mxArray。成功返回 0，发生错误时返回 1。

传输数据的大小限制为 2 GB。

使用完毕后，请使用 mxDestroyArray 销毁此例程创建的 mxArray。

#### 输入参数

**ep — 引擎指针**
`mwPointer`

引擎指针，指定为 mwPointer。

**name — mxArray 的名称**
`character*(*)`

要从 MATLAB 工作区获取的 mxArray 的名称，指定为 character*(*).

**pm — mxArray 指针**
`mwPointer`

mxArray 指针，指定为 mwPointer。

#### 输出参数

**ptr — mxArray 指针**
`mwPointer | NULL`

指向新分配的 mxArray 结构的指针，以 mwPointer 形式返回。如果尝试失败，则返回 NULL。如果命名变量不存在，engGetVariable 将失败。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxDestroyArray | engPutVariable

### engOpen (Fortran)

启动 MATLAB 引擎会话

#### Fortran 语法

```fortran
#include "engine.h"
mwPointer engOpen(startcmd)
character*(*) startcmd
```

#### 描述

engOpen 启动一个 MATLAB 进程，以便将 MATLAB 用作计算引擎。

##### Windows 平台

engOpen 在没有桌面的情况下启动 MATLAB。该函数打开一个与 MATLAB 的 COM 通道。您在安装期间注册的 MATLAB 软件将启动。如果您在安装期间未注册，请参阅“将 MATLAB 注册为 COM 服务器”。

##### UNIX 平台

在 UNIX 系统上，engOpen：

1.  创建两个管道。
2.  分叉一个新进程。设置管道以将 MATLAB（父）软件的 *stdin* 和 *stdout* 传递到引擎程序（子）中的两个文件描述符。
3.  执行命令以运行 MATLAB 软件（rsh 用于远程执行）。

#### 输入参数

**startcmd — MATLAB 启动命令**
`character*(*) | NULL`

MATLAB 启动命令，指定为 character*(*)

在 Windows 系统上，startcmd 字符串必须为 NULL。

在 UNIX 系统上：

-   如果 startcmd 为 NULL 或空字符串，则 engOpen 使用命令 matlab 在当前主机上启动 MATLAB 进程。如果 startcmd 是主机名，则 engOpen 通过将指定的主机名字符串嵌入更大的字符串中，在指定主机上启动 MATLAB 进程：

    "rsh hostname "/bin/csh -c 'setenv DISPLAY\n    hostname:0; matlab'""

-   如果 startcmd 是任何其他字符串（包含空格或非字母数字字符），则 MATLAB 将按字面意思执行该字符串。

#### 输出参数

**ptr — MATLAB 引擎句柄**
`mwPointer | NULL`

MATLAB 引擎句柄，指定为 `mwPointer`。如果打开失败，则返回 `NULL`。

#### 示例

参见 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- fengdemo.F 提供了一个 Fortran 示例。

#### 版本历史

在 R2006a 之前引入

### engOutputBuffer (Fortran)

指定 MATLAB 输出的缓冲区

#### Fortran 语法

```fortran
#include "engine.h"
integer*4 engOutputBuffer(ep, p)
mwPointer ep
character*n p
```

#### 描述

engOutputBuffer 定义一个字符缓冲区，供 engEvalString 返回通常显示在屏幕上的任何输出。如果传递给它一个 NULL 引擎指针，则返回 1。否则，返回 0。

engEvalString 的默认行为是丢弃其执行的命令引起的任何标准输出。使用非零长度的缓冲区调用 engOutputBuffer 会告诉任何后续的 engEvalString 调用将输出保存在 p 指向的字符缓冲区中。

要在 Fortran 中关闭输出缓冲，请使用：

```fortran
engOutputBuffer(ep, '')
```

> 注意 engEvalString 返回的缓冲区不是以 NULL 结尾的。

#### 输入参数

**ep — 引擎指针**
`mwPointer`

引擎指针，指定为 mwPointer。

**p — 字符缓冲区指针**
`character*n`

字符缓冲区指针，指定为 character*n，其中 n 是缓冲区的长度。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

engOpen | engEvalString

### engPutVariable (Fortran)

将变量放入 MATLAB 引擎工作区

#### Fortran 语法

```fortran
#include "engine.h"
integer*4 engPutVariable(ep, name, pm)
mwPointer ep, pm
character*(*) name
```

#### 描述

engPutVariable 将 mxArray pm 写入引擎 ep，并赋予其变量名 name。

如果 mxArray 在工作区中不存在，该函数将创建它。如果工作区中存在同名的 mxArray，该函数将用新的 mxArray 替换现有的 mxArray。

传输数据的大小限制为 2 GB。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 i、j、mode、char、size 或 path。要确定特定名称是否与 MATLAB 函数关联，请使用 which 函数。

引擎应用程序拥有原始 mxArray 并负责释放其内存。虽然 engPutVariable 函数将 mxArray 的副本发送到 MATLAB 工作区，但引擎应用程序无需考虑或释放副本的内存。

#### 输入参数

**ep — 引擎指针**
`mwPointer`

引擎指针，指定为 mwPointer。

**name — mxArray 的名称**
`character*(*)`

MATLAB 工作区中 mxArray 的名称，指定为 character*(*)

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

engGetVariable

### matClose (C 和 Fortran)

关闭 MAT 文件

#### C 语法

```c
#include "mat.h"
int matClose(MATFile *mfp);
```

#### Fortran 语法

```fortran
#include "mat.h"
integer*4 matClose(mfp)
mwPointer mfp
```

#### 参数

mfp
    指向 MAT 文件信息的指针

#### 返回值

写入错误时返回 EOF（Fortran 中为 -1），成功时返回 0。

#### 描述

matClose 关闭与 mfp 关联的 MAT 文件。

#### 示例

参见 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matcreat.c
- matdgns.c
- matdemo1.F
- matdemo2.F

#### 另请参阅

matOpen

#### 版本历史

在 R2006a 之前引入

### matDeleteVariable（C 和 Fortran）

从 MAT 文件中删除数组

#### C 语法

```c
#include "mat.h"
int matDeleteVariable(MATFile *mfp, const char *name);
```

#### Fortran 语法

```fortran
#include "mat.h"
integer*4 matDeleteVariable(mfp, name)
mwPointer mfp
character*(*) name
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- name
    要删除的 mxArray 的名称

#### 返回值

成功时返回 0，否则返回非零值。

#### 说明

matDeleteVariable 从 mfp 指向的 MAT 文件中删除指定名称的 mxArray。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matdemo1.F

#### 版本历史

在 R2006a 之前引入

### MATFile（C 和 Fortran）

MAT 文件的类型

#### 说明

MAT 文件对象的句柄。MAT 文件是 MATLAB 软件用于将数据保存到磁盘的数据文件格式。

MATFile 是一种 C 语言不透明类型。

MAT 文件接口库包含用于读写 MAT 文件的例程。您可以从自己的 C/C++ 和 Fortran 程序中调用这些例程，使用 MATFile 来访问您的数据文件。

包含此类型的头文件是：

```c
#include "mat.h"
```

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matcreat.c
- matdgn s.c
- matdemo1.F
- matdemo2.F

#### 另请参阅

matOpen, matClose, matPutVariable, matGetVariable, mxDestroyArray

### matGetDir（C 和 Fortran）

MAT 文件中的变量列表

#### C 语法

```c
#include "mat.h"
char **matGetDir(MATFile *mfp, int *num);
```

#### Fortran 语法

```fortran
#include "mat.h"
mwPointer matGetDir(mfp, num)
mwPointer mfp
integer*4 num
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- num
    指向包含 MAT 文件中 mxArray 数量的变量的指针

#### 返回值

指向一个内部数组的指针，该数组包含指向 mfp 指向的 MAT 文件中 mxArray 名称的指针。在 C 中，每个名称都是一个以 NULL 结尾的字符串。num 输出参数是内部数组的长度（MAT 文件中 mxArray 的数量）。如果 num 为零，则 mfp 不包含任何数组。

matGetDir 在 C 中返回 NULL（在 Fortran 中返回 0）。如果 matGetDir 失败，则将 num 设置为负数。

#### 说明

此例程为您提供 MAT 文件中包含的 mxArray 名称列表。

matGetDir 使用 mxMalloc 为字符串内部数组分配内存。使用完数组后，请使用 mxFree 释放内存。

MATLAB 变量名的最大长度为 mxMAXNAM，定义在 C 头文件 matrix.h 中。

#### 示例

请参阅 matlabroot/extern/examples/eng_mat 中的以下示例：

- matcreat.c
- matdgnS.c
- matdemo2.F

#### 版本历史

在 R2006a 之前引入

### matGetFp（C）

指向 MAT 文件的文件指针

#### C 语法

```c
#include "mat.h"
FILE *matGetFp(MATFile *mfp);
```

#### 参数

- mfp
    指向 MAT 文件信息的指针

#### 返回值

指向句柄为 mfp 的 MAT 文件的 C 文件句柄。如果 mfp 是指向基于 HDF5 格式的 MAT 文件的句柄，则返回 NULL。

#### 说明

使用 matGetFp 获取指向 MAT 文件的 C 文件句柄。标准 C 库例程（如 ferror 和 feof）使用文件句柄来检查错误。

#### 版本历史

在 R2006a 之前引入

### matGetNextVariable（C 和 Fortran）

MAT 文件中的下一个数组

#### C 语法

```c
#include "mat.h"
mxArray *matGetNextVariable(MATFile *mfp, const char **name);
```

#### Fortran 语法

```fortran
#include "mat.h"
mwPointer matGetNextVariable(mfp, name)
mwPointer mfp
character*(*) name
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- name
    指向包含 mxArray 名称的变量的指针

#### 返回值

指向新分配的 mxArray 结构的指针，该结构表示 mfp 指向的 MAT 文件中的下一个 mxArray。该函数在 name 中返回 mxArray 的名称。

matGetNextVariable 在文件结束或出现错误条件时，在 C 中返回 NULL（在 Fortran 中返回 0）。在 C 中，使用标准 C 库中的 feof 和 ferror 来确定状态。

#### 说明

matGetNextVariable 允许您按顺序遍历 MAT 文件，并在一次传递中读取每个 mxArray。该函数从 mfp 指向的 MAT 文件中读取并返回下一个 mxArray。

在使用 matOpen 打开 MAT 文件后立即使用 matGetNextVariable，不要与其他 MAT 文件例程一起使用。否则，“下一个 mxArray”的概念是未定义的。

使用完此例程创建的 mxArray 后，请使用 mxDestroyArray 销毁它。

连续调用 matGetNextVariable 返回的变量顺序不保证与变量写入的顺序相同。

#### 示例

请参阅 matlabroot/extern/examples/eng_mat 中的以下示例：

- matdgs.c
- matdemo2.F

#### 另请参阅

matGetNextVariableInfo, matGetVariable, mxDestroyArray

#### 版本历史

在 R2006a 之前引入

### matGetNextVariableInfo（C 和 Fortran）

仅数组头信息

#### C 语法

```c
#include "mat.h"
mxArray *matGetNextVariableInfo(MATFile *mfp, const char **name);
```

#### Fortran 语法

```fortran
#include "mat.h"
mwPointer matGetNextVariableInfo(mfp, name)
mwPointer mfp
character*(*) name
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- name
    指向包含 mxArray 名称的变量的指针

#### 返回值

指向新分配的 mxArray 结构的指针，该结构表示 mfp 指向的 MAT 文件中下一个 mxArray 的头信息。该函数在 name 中返回 mxArray 的名称。

matGetNextVariableInfo 在到达文件结束或出现错误条件时，在 C 中返回 NULL（在 Fortran 中返回 0）。在 C 中，使用标准 C 库中的 feof 和 ferror 来确定状态。

#### 说明

matGetNextVariableInfo 仅从当前文件偏移量加载数组头信息，包括除 pr、pi、ir 和 jc 之外的所有内容。

如果使用 matGetVariable 加载时 pr、pi、ir 和 jc 是非零值，则 matGetNextVariableInfo 会将它们设置为 -1。这些头信息仅供参考使用。切勿将此数据传回 MATLAB 工作区或保存到 MAT 文件中。

使用完此例程创建的 mxArray 后，请使用 mxDestroyArray 销毁它。

连续调用 matGetNextVariableInfo 返回的变量顺序不保证与变量写入的顺序相同。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matdgs.c
- matdemo2.F

#### 另请参阅

matGetNextVariable, matGetVariableInfo

#### 版本历史

**在 R2006a 之前引入**

### matGetVariable（C 和 Fortran）

从 MAT 文件中获取数组

#### C 语法

```c
#include "mat.h"
mxArray *matGetVariable(MATFile *mfp, const char *name);
```

#### Fortran 语法

```fortran
#include "mat.h"
mwPointer matGetVariable(mfp, name)
mwPointer mfp
character*(*) name
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- name
    要从 MAT 文件中获取的 mxArray 的名称

#### 返回值

指向新分配的 mxArray 结构的指针，该结构表示 mfp 指向的 MAT 文件中名为 name 的 mxArray。

matGetVariable 在尝试返回名为 name 的 mxArray 失败时，在 C 中返回 NULL（在 Fortran 中返回 0）。

#### 说明

此例程允许您将 mxArray 从 MAT 文件中复制出来。

使用完此例程创建的 mxArray 后，请使用 mxDestroyArray 销毁它。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matcreat.c
- matdemo1.F

#### 另请参阅

matPutVariable, mxDestroyArray

#### 版本历史

在 R2006a 之前引入

### matGetVariableInfo（C 和 Fortran）

仅数组头信息

#### C 语法

```c
#include "mat.h"
mxArray *matGetVariableInfo(MATFile *mfp, const char *name);
```

#### Fortran 语法

```fortran
#include "mat.h"
mwPointer matGetVariableInfo(mfp, name)
mwPointer mfp
character*(*) name
```

#### 参数

- mfp
    指向 MAT 文件信息的指针
- name
    要从 MAT 文件中获取的 mxArray 的名称

#### 返回值

指向新分配的 mxArray 结构的指针，该结构表示 mfp 指向的 MAT 文件中名为 name 的 mxArray 的头信息。

matGetVariableInfo 在尝试返回名为 name 的 mxArray 的头信息失败时，在 C 中返回 NULL（在 Fortran 中返回 0）。

#### 说明

matGetVariableInfo 仅加载数组头信息，包括除 pr、pi、ir 和 jc 之外的所有内容。它通过其叶元素递归创建单元格和结构，但不包括 pr、pi、ir 和 jc。

如果使用 matGetVariable 加载时 pr、pi、ir 和 jc 是非零值，则 matGetVariableInfo 会将它们设置为 -1。这些头信息仅供参考使用。切勿将此数据传回 MATLAB 工作区或保存到 MAT 文件中。

使用完此例程创建的 mxArray 后，请使用 mxDestroyArray 销毁它。

#### 示例

请参阅 matlabroot/extern/examples/eng_mat 中的以下示例：

- matdemo2.F

#### 另请参阅

matGetVariable

#### 版本历史

在 R2006a 之前引入

### matGetErrno（C 和 Fortran）

MAT 文件 API 的错误代码

#### C 语法

```c
#include "mat.h"
matError matGetErrno(MATFile *mfp)
```

#### Fortran 语法

```fortran
#include "mat.h"
matError matGetErrno(mfp)
mwPointer mfp
```

#### 参数

mfp
    指向 MAT 文件的指针

#### 返回值

matError 错误代码枚举

```c
typedef enum {
    mat_NO_ERROR = 0,
    mat_UNKNOWN_ERROR,
    mat_GENERIC_READ_ERROR,
    mat_GENERIC_WRITE_ERROR,

    mat_INDEX_TOO_BIG,
    /* 读取时错误，表示（通常）在 64 位平台上写入的索引或维度
     * 超过了 2^32，而我们正尝试在 32 位平台上读取它。 */

    mat_FILE_FORMAT_VIOLATION,
    /* 读取时错误，表示 MAT 文件内部的某些数据或结构
     * 有问题 - 已损坏或写入不正确。 */

    mat_FAIL_TO_IDENTIFY,
    /* 读取时错误，表示文件内容与任何已知类型的 MAT 文件
     * 都不匹配。 */

    mat_BAD_ARGUMENT,
    /* 传递给 MAT API 的数据不合适 */

    mat_OUTPUT_BAD_DATA,
    /* 写入时错误，表示 mxArray 中的某些内容使其
     * 不适合写入。 */

    mat_FULL_OBJECT_OUTPUT_CONVERT,
    /* 写入时错误，表示将对象（不透明或 OOPS）转换为可保存形式
     * 失败。 在这种情况下，该对象是变量的值，
     * 该变量将根本不会被保存。 */

    mat_PART_OBJECT_OUTPUT_CONVERT,
    /* 写入时错误，表示将对象（不透明或 OOPS）转换为可保存形式
     * 失败。 在这种情况下，该对象是变量字段或元素中的值，
     * 该变量将被保存，但该字段或元素为空。 */

    mat_FULL_OBJECT_INPUT_CONVERT,
    /* 读取时错误，表示将可保存数据转换为对象（不透明或 OOPS）
     * 失败。 在这种情况下，该对象是变量的值，
     * 该变量未被加载。 */

    mat_PART_OBJECT_INPUT_CONVERT,
    /* 读取时错误，表示将可保存数据转换为对象（不透明或 OOPS）
     * 失败。 在这种情况下，该对象是变量字段或元素中的值，
     * 该变量将被加载，但该字段或元素为空。 */

    mat_OPERATION_NOT_SUPPORTED,
    /* 错误，表示特定的 MAT API 操作
     * 在此类型的 MAT 文件或此类型的流上不受支持。 */

    mat_OUT_OF_MEMORY,
    /* MAT 库内部操作遇到内存不足。 */

    mat_BAD_VARIABLE_NAME,
    /* MATLAB 变量的名称包含非法字符，
     * 或超过了该文件格式允许的长度。 */

    mat_OPERATION_PROHIBITED_IN_WRITE_MODE,
    /* 请求的操作仅在文件以读取或更新模式打开时可用。
       例如：matGetDir。 */

    mat_OPERATION_PROHIBITED_IN_READ_MODE,
    /* 请求的操作仅在文件以写入或更新模式打开时可用。
       例如：matPutVariable。 */

    mat_WRITE_VARIABLE_DOES_NOT_EXIST,
    /* 需要变量已存在的写操作未在文件中找到该变量。
     * 例如：matDeleteVariable。 */

    mat_READ_VARIABLE_DOES_NOT_EXIST,
    /* 需要变量已存在的读操作未在文件中找到该变量。
     * 例如：matGetVariable。 */

    mat_FILESYSTEM_COULD_NOT_OPEN,
    /* MAT 模块无法打开请求的文件。 */

    mat_FILESYSTEM_COULD_NOT_OPEN_TEMPORARY,
    /* MAT 模块无法打开临时文件。 */

    mat_FILESYSTEM_COULD_NOT_REOPEN,
    /* MAT 模块无法重新打开请求的文件。 */

    mat_BAD_OPEN_MODE,
    /* matOpen 的 mode 参数与任何预期值都不匹配 */

    mat_FILESYSTEM_ERROR_ON_CLOSE,
    /* MAT 模块在关闭文件时出错。 可能表示文件系统已满。 */

} matError;
```

#### 版本历史

在 R2011a 中引入

### matlab.engine.connect_matlab

将共享的 MATLAB 会话连接到 MATLAB Engine for Python

#### 语法

```python
eng = matlab.engine.connect_matlab(name=None)
eng = matlab.engine.connect_matlab(___,background)
eng = matlab.engine.connect_matlab(___,async)
```

#### 描述

eng = matlab.engine.connect_matlab(name=None) 连接到名为 name 的共享 MATLAB 会话，并返回一个 MatlabEngine 对象作为 eng。输入参数 name 指定已在本地计算机上运行的 MATLAB 会话的名称。

- 如果您指定了 name，但引擎找不到同名的共享 MATLAB 会话，则会收到 EngineError 异常。
- 如果您未指定 name，且引擎找不到任何共享 MATLAB 会话，则会启动一个新的共享 MATLAB 会话。
- 如果您未指定 name，且引擎找到多个正在运行的共享 MATLAB 会话，则会连接到第一个创建的会话。

eng = matlab.engine.connect_matlab(___,background) 如果 background 为 True，则异步连接。您可以将此语法与上一个语法中的 name 输入参数一起使用。

eng = matlab.engine.connect_matlab(___,async) 如果 async 为 True，则异步连接。不推荐使用。请改用 background 参数。不适用于 Python® 版本 3.7 或更高版本。有关更多信息，请参阅第 1-235 页的“兼容性注意事项”。

#### 示例

##### 连接到 MATLAB 会话

连接到已在本地计算机上运行的共享 MATLAB 会话。

```python
import matlab.engine
eng = matlab.engine.connect_matlab()
eng.sqrt(4.0)

2.0
```

matlab.engine.connect_matlab 连接到第一个创建的共享 MATLAB 会话。如果没有共享的 MATLAB 会话，则 matlab.engine.connect_matlab 会启动一个新会话。

##### 按名称连接到 MATLAB 会话

当本地计算机上有多个共享 MATLAB 会话时，通过指定名称一次连接到两个不同的会话。

连接到第一个创建的 MATLAB 会话。

```python
import matlab.engine
names = matlab.engine.find_matlab()
names
```

```
('MATLAB_6830', 'MATLAB_7090')
```

连接到下一个 MATLAB 会话。

```python
eng = matlab.engine.connect_matlab('MATLAB_7090')
eng.sqrt(4.0)
```

```
2.0
```

#### 输入参数

**name — 共享 MATLAB 会话的名称**
字符数组

共享 MATLAB 会话的名称，指定为字符数组。该名称必须是有效的 MATLAB 变量名。

**background — 同步或异步启动 MATLAB**
False（默认） | 逻辑值

同步或异步连接到 MATLAB，指定为逻辑关键字参数。
示例：`matlab.engine.connect_matlab(background=True)`

**async — 同步或异步启动 MATLAB**
False（默认） | 逻辑值

同步或异步连接到 MATLAB，指定为逻辑关键字参数。不推荐使用。请改用 `background` 参数。有关更多信息，请参阅第 1-250 页的“兼容性注意事项”。

#### 输出参数

**eng — 用于与 MATLAB 通信的 Python 变量**
MatlabEngine 对象

用于与 MATLAB 通信的 Python 变量，作为 `MatlabEngine` 对象返回。`eng` 与已在本地计算机上运行的共享 MATLAB 会话进行通信。

#### 限制

- 不要多次将引擎连接到同一个共享 MATLAB 会话。

#### 版本历史

**在 R2015b 中引入**

**R2019a：使用 background 参数异步启动引擎**

从 Python 版本 3.7 开始，`async` 是关键字，不能用作 `matlab.engine.start_matlab` 的参数。对于所有支持的 Python 版本（如“按版本列出的与 MATLAB 产品兼容的 Python 版本”中所列），请改用 `background` 参数。

#### 另请参阅

`matlab.engine.find_matlab` | `matlab.engine.MatlabEngine`

#### 主题

- “将 Python 连接到正在运行的 MATLAB 会话”
- “从 Python 调用 MATLAB”

### matlab.engine.find_matlab

查找共享的 MATLAB 会话以连接到 MATLAB Engine for Python

#### 语法

```python
names = matlab.engine.find_matlab()
```

#### 描述

names = matlab.engine.find_matlab() 查找本地计算机上的所有共享 MATLAB 会话，并以元组形式返回它们的名称。names 中的任何名称都可以作为 matlab.engine.connect_matlab 的输入参数。如果本地计算机上没有运行共享会话，则 matlab.engine.find_matlab 返回一个空元组。

#### 示例

##### 查找共享 MATLAB 会话

识别本地计算机上运行的共享 MATLAB 会话，并连接到其中一个。

```python
import matlab.engine
names = matlab.engine.find_matlab()
names

('MATLAB_6830', 'MATLAB_7090')
```

有两个共享 MATLAB 会话正在运行，因此 matlab.engine.find_matlab 在元组中返回两个名称。

连接到第一个共享 MATLAB 会话。

```python
eng = matlab.engine.connect_matlab('MATLAB_6830')
```

#### 版本历史

在 R2015b 中引入

#### 另请参阅

matlab.engine.connect_matlab

#### 主题

- “将 Python 连接到正在运行的 MATLAB 会话”
- “从 Python 调用 MATLAB”

### matlab.engine.FutureResult 类

**包：** matlab.engine

存储在 Python 对象中的 MATLAB 函数异步调用结果

#### 描述

`FutureResult` 类将 MATLAB 函数异步调用的结果存储在 Python 对象中。

#### 创建

MATLAB Engine for Python 在异步调用 MATLAB 函数时会创建一个 `FutureResult` 对象。无需调用 `matlab.engine.FutureResult()` 来创建自己的 `FutureResult` 对象。

#### 方法

**公共方法**

- `cancel`：取消从 Python 对 MATLAB 函数的异步调用
- `cancelled`：从 Python 对 MATLAB 函数异步调用的取消状态
- `done`：从 Python 对 MATLAB 函数异步调用的完成状态
- `result`：从 Python 对 MATLAB 函数异步调用的结果

#### 异常

- `SyntaxError`：Python 异常，函数调用中的语法错误
- `TypeError`：Python 异常，不支持的输出参数数据类型
- `matlab.engine.CancelledError`：MATLAB 引擎无法取消函数调用
- `matlab.engine.InterruptedError`：函数调用被中断
- `matlab.engine.MatlabExecutionError`：函数调用执行失败
- `matlab.engine.RejectedExecutionError`：引擎已终止
- `matlab.engine.TimeoutError`：无法在超时时间内返回结果

#### 示例

**从 Python 获取异步 MATLAB 调用的结果**

从 Python 调用 MATLAB `sqrt` 函数。将 `background` 设置为 `True` 以进行异步函数调用。

```
import matlab.engine
eng = matlab.engine.start_matlab()
future = eng.sqrt(4.0,background=True)
ret = future.result()
print(ret)

2.0
```

#### 版本历史

在 R2014b 中引入

#### 另请参阅

matlab.engine.MatlabEngine

#### 主题

- "从 Python 调用 MATLAB 函数"
- "从 Python 异步调用 MATLAB 函数"

### cancel

**类：** `matlab.engine.FutureResult`
**包：** `matlab.engine`

取消从 Python 对 MATLAB 函数的异步调用

#### 语法

```
tf = FutureResult.cancel()
```

#### 描述

`tf = FutureResult.cancel()` 取消从 Python 异步调用的 MATLAB 函数。如果成功取消函数，`FutureResult.cancel` 返回 `True`；如果无法取消函数，则返回 `False`。

#### 输出参数

**tf — 取消状态**
`True | False`

取消状态，以 `True` 或 `False` 形式返回。如果 `FutureResult.cancel` 成功取消异步函数调用，则状态 `tf` 为 `True`，否则为 `False`。

#### 示例

##### 取消异步调用

在 MATLAB 中启动一个无限循环，并异步调用 `eval` 函数。然后，取消它。

```
import matlab.engine
eng = matlab.engine.start_matlab()
ret = eng.eval("while 1; end",nargout=0,background=True)
tf = ret.cancel()
print(tf)

True
```

### cancelled

**类：** `matlab.engine.FutureResult`
**包：** `matlab.engine`

从 Python 对 MATLAB 函数异步调用的取消状态

#### 语法

```
tf = FutureResult.cancelled()
```

#### 描述

`tf = FutureResult.cancelled()` 返回从 Python 异步调用的 MATLAB 函数的取消状态。如果之前对 `FutureResult.cancel` 的调用成功，则 `FutureResult.cancelled` 返回 `True`，否则返回 `False`。

#### 输出参数

**tf — 取消状态**
`True | False`

异步函数调用的取消状态，以 `True` 或 `False` 形式返回。

#### 示例

##### 检查异步调用的取消状态

在 MATLAB 中启动一个无限循环，并异步调用 `eval` 函数。取消它并检查引擎是否已停止循环。

```
import matlab.engine
eng = matlab.engine.start_matlab()
ret = eng.eval("while 1; end",nargout=0,background=True)
eval_stop = ret.cancel()
tf = ret.cancelled()
print(tf)

True
```

### done

**类：** `matlab.engine.FutureResult`
**包：** `matlab.engine`

从 Python 对 MATLAB 函数异步调用的完成状态

#### 语法

```
tf = FutureResult.done()
```

#### 描述

`tf = FutureResult.done()` 返回从 Python 异步调用的 MATLAB 函数的完成状态。如果函数已完成，则 `FutureResult.done` 返回 `True`；如果尚未完成，则返回 `False`。

#### 输出参数

**tf** — 异步函数调用的完成状态
`True | False`

异步函数调用的完成状态，以 `True` 或 `False` 形式返回。

#### 示例

##### 检查异步调用是否完成

使用 `background=True` 调用 MATLAB `sqrt` 函数。检查 `ret` 的状态以了解 `sqrt` 是否已完成。

```
import matlab.engine
eng = matlab.engine.start_matlab()
ret = eng.sqrt(4.0,background=True)
tf = ret.done()
print(tf)

True
```

当 `ret.done()` 返回 `True` 时，您可以调用 `ret.result()` 来返回平方根。

### result

**类：** `matlab.engine.FutureResult`
**包：** `matlab.engine`

从 Python 对 MATLAB 函数异步调用的结果

#### 语法

```
ret = FutureResult.result(timeout=None)
```

#### 描述

`ret = FutureResult.result(timeout=None)` 返回从 Python 异步调用的 MATLAB 函数的实际结果。

#### 输入参数

**timeout — 超时值（秒）**
`None`（默认） | Python `float`

超时值（秒），指定为 Python 数据类型 `float`，用于等待函数调用的结果。如果 `timeout = None`，`FutureResult.result` 函数将等待函数调用完成，然后返回结果。

#### 输出参数

**ret — 异步函数调用的结果**
Python 对象

异步函数调用的结果，以 Python 对象形式返回，即 MATLAB 函数调用的实际输出参数。

#### 示例

##### 从异步调用获取 MATLAB 输出参数

从 Python 调用 MATLAB `sqrt` 函数。将 `background` 设置为 `True`，并从 `FutureResult` 对象获取平方根。

```
import matlab.engine
eng = matlab.engine.start_matlab()
future = eng.sqrt(4.0,background=True)
ret = future.result()
print(ret)

2.0
```

### matlab.engine.MatlabEngine

**包：** matlab.engine

在 Python 会话中使用 MATLAB 作为计算引擎的 Python 对象

#### 描述

`MatlabEngine` 类使用 MATLAB 进程作为 Python 的计算引擎。您可以将 MATLAB 函数作为 `MatlabEngine` 对象的方法进行调用，因为这些函数在调用时会被动态调用。您也可以调用自己定义的函数和脚本。您可以向与 `MatlabEngine` 对象关联的 MATLAB 工作区发送数据，以及从中检索数据。

#### 创建

`matlab.engine.start_matlab` 方法每次调用时都会创建一个 `MatlabEngine` 对象。无需调用 `matlab.engine.MatlabEngine()` 来创建自己的 `MatlabEngine` 对象。

#### 属性

| 属性 | 描述 |
| :--- | :--- |
| workspace | 包含 MATLAB 变量引用的 Python 字典。您可以通过工作区向 MATLAB 变量分配数据以及从中获取数据。您创建的每个 MATLAB 变量的名称都将成为工作区字典中的一个键。工作区中的键必须是有效的 MATLAB 标识符（例如，不能使用数字作为键）。 |

#### 方法

##### 公共方法

| 方法 | 描述 |
| :--- | :--- |
| `matlab.engine.start_matlab` | 启动 MATLAB。 |
| `matlab.engine.find_matlab` | 查找共享的 MATLAB 会话以连接到 MATLAB Engine for Python。 |
| `matlab.engine.connect_matlab` | 连接到共享的 MATLAB 会话。 |

##### 专用运算符和函数

您可以将任何 MATLAB 函数作为 `MatlabEngine` 对象的方法进行调用。引擎在调用函数时会动态调用 MATLAB 函数。语法显示了函数调用的位置参数、关键字参数和输出参数。

```
ret =
MatlabEngine.matlabfunc(*args,nargout=1,background=False,stdout=sys.stdout,stderr=sys.stderr)
```

将 *matlabfunc* 替换为任何 MATLAB 函数的名称（例如 *isprime* 或 *sqrt*）。将 *args* 替换为您调用的 MATLAB 函数的输入参数。关键字参数指定：

- 函数返回的输出参数数量
- 引擎是否异步调用函数
- 引擎将函数的标准输出和标准错误发送到何处

仅在指定非语法中所示默认值的值时才指定关键字参数。

##### MATLAB 函数的输入参数

| 参数 | 描述 | Python 类型 |
| :--- | :--- | :--- |
| *args | MATLAB 函数的输入参数，指定为位置参数 | 引擎可以转换为 MATLAB 类型的任何 Python 类型 |

##### 引擎的关键字参数

| 参数 | 描述 | Python 类型 |
| :--- | :--- | :--- |
| nargout | MATLAB 函数的输出参数数量 | `int`<br>默认值：1 |
| background | 异步调用 MATLAB 函数的标志<br><br>`background` 是 `async` 的别名。但是，从 Python 版本 3.7 开始，`async` 是一个关键字，不能用作参数。对于所有支持的 Python 版本，请使用 `background` 参数代替 `async`。 | `bool`<br>默认值：`False` |
| stdout | 标准输出 | `io.StringIO` 对象<br>默认值：`sys.stdout` |
| stderr | 标准错误 | `io.StringIO` 对象<br>默认值：`sys.stderr` |

#### 输出参数

| 输出类型 | 描述 | 必需的关键字参数 |
| :--- | :--- | :--- |
| Python 变量 | MATLAB 函数的一个输出参数 | 默认值 |
| 元组 | MATLAB 函数的多个输出参数 | `nargout=n`（其中 n > 1） |

## 1 API 参考

| 输出类型 | 描述 | 必需的关键字参数 |
|---|---|---|
| 无 | MATLAB 函数无输出参数 | nargout=0 |
| FutureResult 对象 | 异步调用 MATLAB 函数时输出参数的占位符 | background=True |

#### 异常

| 异常 | 描述 |
|---|---|
| MatlabExecutionError | 函数调用执行失败 |
| RejectedExecutionError | MATLAB 引擎已终止 |
| SyntaxError | 函数调用中存在语法错误 |
| TypeError | 不支持输入或输出参数的数据类型 |

#### 示例

##### 从 Python 调用 MATLAB 函数

使用引擎从 Python 调用 MATLAB 的 sqrt 函数。

```
import matlab.engine
eng = matlab.engine.start_matlab()
ret = eng.sqrt(4.0)
print(ret)

2.0
```

##### 将数组放入 MATLAB 工作区

在 Python 中创建一个数组并将其放入 MATLAB 工作区。

```
import matlab.engine
eng = matlab.engine.start_matlab()
px = eng.linspace(0.0,6.28,1000)
```

px 是一个 MATLAB 数组，但 `eng.linspace` 将其返回给了 Python。要在 MATLAB 中使用它，请将该数组放入 MATLAB 工作区。

```
eng.workspace['mx'] = px
```

当你向引擎工作区字典添加一个条目时，你同时也创建了一个 MATLAB 变量。引擎会将数据转换为 MATLAB 数据类型。

##### 从 MATLAB 工作区获取数据

从 MATLAB 工作区获取 pi 并将其复制到 Python 变量中。

```
import matlab.engine
eng = matlab.engine.start_matlab()
eng.eval('a = pi;',nargout=0)
mpi = eng.workspace['a']
print(mpi)
```

3.14159265359

#### 版本历史

在 R2014b 中引入

#### 另请参阅

`matlab.engine.start_matlab` | `matlab.engine.connect_matlab` | `matlab.engine.find_matlab` | `matlab.engine.FutureResult`

#### 主题

- "从 Python 调用 MATLAB 函数"
- "从 Python 异步调用 MATLAB 函数"
- "将标准输出和错误重定向到 Python"
- "从 Python 调用 MATLAB"

### matlab.engine.start_matlab

启动用于 Python 的 MATLAB 引擎

#### 语法

```
eng = matlab.engine.start_matlab()

eng = matlab.engine.start_matlab(option)
eng = matlab.engine.start_matlab(background)
eng = matlab.engine.start_matlab(async)
eng = matlab.engine.start_matlab(___)
```

#### 描述

`eng = matlab.engine.start_matlab()` 启动一个新的 MATLAB 进程，并返回 Python 变量 `eng`，这是一个用于与 MATLAB 进程通信的 `MatlabEngine` 对象。

如果无法启动 MATLAB，引擎会引发 `EngineError` 异常。

`eng = matlab.engine.start_matlab(option)` 使用 `option` 指定的启动选项。

例如，调用 `matlab.engine.start_matlab('-desktop')` 可从 Python 启动 MATLAB 桌面。

`eng = matlab.engine.start_matlab(background)` 如果 `background` 为 `True`，则异步启动 MATLAB。

`eng = matlab.engine.start_matlab(async)` 如果 `async` 为 `True`，则异步启动 MATLAB。不推荐使用。请改用 `background` 参数。不适用于 Python 3.7 或更高版本。更多信息，请参阅第 1-250 页的“兼容性注意事项”。

`eng = matlab.engine.start_matlab(___)` 可以包含前述语法中的任何输入参数。

#### 示例

##### 从 Python 启动 MATLAB 引擎

从 Python 命令行启动一个引擎和一个新的 MATLAB 进程。

```
import matlab.engine
eng = matlab.engine.start_matlab()
```

##### 启动多个引擎

从每个引擎启动不同的 MATLAB 进程。

```
import matlab.engine
eng1 = matlab.engine.start_matlab()
eng2 = matlab.engine.start_matlab()
```

##### 使用引擎启动 MATLAB 桌面

启动带有 MATLAB 桌面的引擎。

```
import matlab.engine
eng = matlab.engine.start_matlab("-desktop")
```

你也可以在启动引擎后启动桌面。

```
import matlab.engine
eng = matlab.engine.start_matlab()
eng.desktop(nargout=0)
```

> **注意** 你可以从桌面和 Python 两者调用 MATLAB 函数。

##### 异步启动引擎

使用 `background=True` 启动引擎。在 MATLAB 启动期间，你可以在 Python 命令行输入命令。

```
import matlab.engine
future = matlab.engine.start_matlab(background=True)
eng = future.result()
eng.sqrt(4.)
```

2.0

#### 输入参数

##### option — MATLAB 进程的启动选项

`'-nodesktop'`（默认）| 字符串

MATLAB 进程的启动选项，指定为字符串。你可以指定多个启动选项。引擎支持所有 MATLAB 启动选项，但第 1-250 页“限制”中列出的选项除外。有关选项列表，请参阅特定平台的命令 `matlab`（Windows）、`matlab`（macOS）或 `matlab`（Linux）。

要使用桌面启动 MATLAB，请使用 `-desktop` 选项。

示例：`matlab.engine.start_matlab('-desktop -r "format short"')` 从 Python 启动桌面。引擎将 `-r "format short"` 传递给 MATLAB。

##### background — 同步或异步启动 MATLAB

`False`（默认）| 逻辑值

同步或异步启动 MATLAB，指定为逻辑关键字参数。`background` 是 `async` 的别名。

示例：`matlab.engine.start_matlab(background=True)`

##### async — 同步或异步启动 MATLAB

`False`（默认）| 逻辑值

同步或异步启动 MATLAB，指定为逻辑关键字参数。不推荐使用。请改用 `background` 参数。更多信息，请参阅第 1-250 页的“兼容性注意事项”。

#### 输出参数

##### eng — 用于与 MATLAB 通信的 Python 变量

`MatlabEngine` 对象 | `FutureResult` 对象

用于与 MATLAB 通信的 Python 变量，如果 `async` 或 `background` 设置为 `False`，则返回 `MatlabEngine` 对象；如果设置为 `True`，则返回 `FutureResult` 对象。

每次调用 `matlab.engine.start_matlab`，它都会启动一个新的 MATLAB 进程。

#### 限制

引擎不支持以下 MATLAB 启动选项：

- -h
- -help
- -?
- -n
- -e
- -softwareopengl
- -logfile

有关 MATLAB 启动选项的信息，请参阅“常用启动选项”。

#### 版本历史

在 R2014b 中引入

##### R2019a：使用 background 参数异步启动引擎

从 Python 3.7 版本开始，`async` 是一个关键字，不能用作 `matlab.engine.start_matlab` 的参数。对于所有支持的 Python 版本（如《按版本列出的与 MATLAB 产品兼容的 Python 版本》中所列），请改用 `background` 参数。

#### 另请参阅

`matlab.engine.MatlabEngine` | `matlab.engine.find_matlab` | `matlab.engine.connect_matlab`

#### 主题

“启动和停止用于 Python 的 MATLAB 引擎”

“指定启动选项”

“常用启动选项”

“从 Python 调用 MATLAB”

### matOpen（C 和 Fortran）

打开 MAT 文件

#### C 语法

```
#include "mat.h"
MATFile *matOpen(const char *filename, const char *mode);
```

#### Fortran 语法

```
#include "mat.h"
mwPointer matOpen(filename, mode)
character*(*) filename, mode
```

#### 参数

filename
    要打开的文件名
mode
    文件打开模式。下表列出了 `mode` 的有效值。

| mode | 描述 |
|---|---|
| r | 以只读方式打开文件；通过检查文件确定 MAT 文件的当前版本并保留当前版本。 |
| u | 以更新方式打开文件，可读可写。如果文件不存在，则不创建文件（等同于 `fopen` 的 `r+` 模式）。通过检查文件确定 MAT 文件的当前版本并保留当前版本。 |
| w | 以只写方式打开文件；删除先前的内容（如果有）。 |
| w4 | 创建与 MATLAB 4 版本及更早版本软件兼容的 MAT 文件。 |
| w6 | 创建与 MATLAB 5 版本（R8）或更早版本软件兼容的 MAT 文件。等同于 `wL` 模式。 |
| wL | 以只写方式打开文件，使用系统默认字符集写入字符数据。使用 MATLAB 6 或 6.5 版本软件读取生成的 MAT 文件。如果不使用 `wL` 模式开关，MATLAB 默认使用 Unicode® 字符编码将字符数据写入 MAT 文件。等同于 `w6` 模式。 |
| w7 | 创建与 MATLAB 7.0 版本（R14）或更早版本软件兼容的 MAT 文件。等同于 `wz` 模式。 |

### matOpen（C 和 Fortran）

打开 MAT 文件

#### C 语法

```
#include "mat.h"
MATFile *matOpen(const char *filename, const char *mode);
```

#### Fortran 语法

```
#include "mat.h"
integer*4 matOpen(filename, mode)
character*(*) filename, mode
```

#### 参数

filename
    要打开的 MAT 文件的名称
mode
    文件访问模式

| 模式 | 描述 |
|------|-------------|
| wz | 打开文件以写入压缩数据。默认情况下，MATLAB 的 save 函数在将工作区变量保存到 MAT 文件时会对其进行压缩。要使用 matOpen 函数创建 MAT 文件时使用相同的压缩比，请使用 wz 选项。等同于 w7 模式。 |
| w7.3 | 创建基于 HDF5 格式的 MAT 文件，该格式可以存储占用超过 2 GB 的对象。 |

#### 返回值

文件句柄，如果打开失败，在 C 中返回 NULL（在 Fortran 中返回 0）。

#### 描述

此例程打开一个 MAT 文件以进行读写。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matcreat.c
- matdgns.c
- matdemo1.F
- matdemo2.F

#### 另请参阅

matClose, save

#### 版本历史

在 R2006a 之前引入

### matPutVariable（C 和 Fortran）

将数组放入 MAT 文件

#### C 语法

```
#include "mat.h"
int matPutVariable(MATFile *mfp, const char *name, const mxArray *pm);
```

#### Fortran 语法

```
#include "mat.h"
integer*4 matPutVariable(mfp, name, pm)
mwPointer mfp, pm
character*(*) name
```

#### 参数

mfp
    指向 MAT 文件信息的指针
name
    要放入 MAT 文件的 mxArray 的名称
pm
    mxArray 指针

#### 返回值

成功时返回 0，发生错误时返回非零值。在 C 中，使用标准 C 库中的 `feof` 和 `ferror` 以及 `matGetFp` 来确定状态。要解释 `matPutVariable` 返回的错误代码，请调用 `matGetErrno`。

#### 描述

此例程将一个 `mxArray` 放入 MAT 文件。

`matPutVariable` 将 `mxArray` pm 写入 MAT 文件 mfp。如果 `mxArray` 在 MAT 文件中不存在，该函数会将其追加到末尾。如果文件中存在同名的 `mxArray`，该函数会通过重写文件用新的 `mxArray` 替换现有的 `mxArray`。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 i、j、mode、char、size 或 path。要确定特定名称是否与 MATLAB 函数关联，请使用 `which` 函数。

新的 `mxArray` 的大小可以与现有的 `mxArray` 不同。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matcreat.c
- matdemo1.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

matGetErrno | matGetVariable | matGetFp

### matPutVariableAsGlobal（C 和 Fortran）

将数组作为来自全局工作区的变量放入 MAT 文件

#### C 语法

```
#include "mat.h"
int matPutVariableAsGlobal(MATFile *mfp, const char *name, const mxArray *pm);
```

#### Fortran 语法

```
#include "mat.h"
integer*4 matPutVariableAsGlobal(mfp, name, pm)
mwPointer mfp, pm
character*(*) name
```

#### 参数

mfp
    指向 MAT 文件信息的指针
name
    要放入 MAT 文件的 mxArray 的名称
pm
    mxArray 指针

#### 返回值

成功时返回 0，发生错误时返回非零值。在 C 中，使用标准 C 库中的 feof 和 ferror 以及 matGetFp 来确定状态。

#### 描述

此例程将一个 mxArray 放入 MAT 文件。matPutVariableAsGlobal 类似于 matPutVariable，不同之处在于 MATLAB 软件会将数组加载到全局工作区，并在本地工作区中设置对其的引用。如果您写入 MATLAB 4 格式的文件，matPutVariableAsGlobal 不会将其作为全局变量加载，其效果与 matPutVariable 相同。

matPutVariableAsGlobal 将 mxArray pm 写入 MAT 文件 mfp。如果 mxArray 在 MAT 文件中不存在，该函数会将其追加到末尾。如果文件中存在同名的 mxArray，该函数会通过重写文件用新的 mxArray 替换现有的 mxArray。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 i、j、mode、char、size 或 path。要确定特定名称是否与 MATLAB 函数关联，请使用 which 函数。

新的 mxArray 的大小可以与现有的 mxArray 不同。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matcreat.c
- matdemo1.F

#### 另请参阅

matPutVariable, matGetFp

#### 版本历史

在 R2006a 之前引入

### mexAtExit（C 和 Fortran）

注册在 MEX 函数清除或 MATLAB 终止时调用的函数

#### C 语法

```
#include "mex.h"
int mexAtExit(void (*ExitFcn)(void));
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mexAtExit(ExitFcn)
subroutine ExitFcn()
```

#### 描述

使用 `mexAtExit` 注册一个函数，该函数将在清除 MEX 函数或终止 MATLAB 之前被调用。`mexAtExit` 使您的 MEX 函数有机会执行诸如释放持久内存和关闭文件等任务。其他典型任务包括关闭流或套接字。

每个 MEX 函数一次只能注册一个活动的退出函数。如果您多次调用 `mexAtExit`，则 MATLAB 将使用最近一次 `mexAtExit` 调用中的 `ExitFcn` 作为退出函数。

如果 MEX 函数被锁定，则无法清除 MEX 文件。因此，如果您尝试清除锁定的 MEX 文件，MATLAB 不会调用 `ExitFcn`。

在 Fortran 中，如果 `ExitFcn` 不在调用 `mexAtExit` 的 Fortran 例程的文件作用域内，请将其声明为 `external`。

> **注意** 在 C MEX 文件中，在 `ExitFcn` 中抛出异常会导致 MATLAB 崩溃。

#### 输入参数

**ExitFcn — 退出时运行的函数**
`void *`

退出时运行的函数，指定为一个指针。

#### 输出参数

**Res — 返回码**
`0`

始终返回 0。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- mexatexit.c

#### 另请参阅

mexLock, mexUnlock

#### 版本历史

在 R2006a 之前引入

### mexCallMATLAB（C）

调用 MATLAB 函数、用户定义函数或 MEX 函数

#### C 语法

```
#include "mex.h"
int mexCallMATLAB(int nlhs, mxArray *plhs[], int nrhs,
    mxArray *prhs[], const char *functionName);
```

#### 描述

> **注意** 要使用现代 C++ 特性和“MATLAB Data API for C++”编写 MEX 函数，请参阅“编写可从 MATLAB 调用的 C++ 函数（MEX 文件）”。

调用 `mexCallMATLAB` 以调用内部 MATLAB 数值函数、MATLAB 运算符、用户定义函数或其他 MEX 函数。

`mexCallMATLAB` 和 `mexEvalString` 都执行 MATLAB 命令。使用 `mexCallMATLAB` 将结果（左侧参数）返回给 MEX 函数。`mexEvalString` 函数不会将值返回给 MEX 函数。

#### 输入参数

**nlhs — 输出参数的数量**
`int`

预期的输出 mxArray 数量，指定为小于或等于 50 的整数。

**plhs — MATLAB 数组**
`mxArray*`

指向 mxArray 输出参数的指针数组。

> **注意** `mexCallMATLAB` 的 `plhs` 参数与 `mexFunction` 的 `plhs` 不同。不要销毁 `mexFunction` 的 `plhs` 中返回的 mxArray。

**nrhs — 输入参数的数量**
`int`

输入 mxArray 的数量，指定为小于或等于 50 的整数。

**prhs — MATLAB 数组**
`mxArray*`

指向 mxArray 输入参数的指针数组。

**functionName — MATLAB 函数名**
`const char*`

要调用的 MATLAB 内置函数、运算符、用户定义函数或 MEX 函数的名称，指定为 `const char*`。

如果 `functionName` 是运算符，请将运算符放在一对双引号内，例如 "+"。

#### 输出参数

**Status — 状态**
`int`

如果成功，函数返回 0；如果不成功，则返回非零值。

#### 错误处理

如果 `functionName` 检测到错误，MATLAB 将终止 MEX 函数并将控制权返回给 MATLAB 提示符。要捕获错误，请使用 `mexCallMATLABWithTrap` 函数。

#### 限制

- 避免在 Simulink® S 函数中使用 `mexCallMATLAB` 函数。如果使用，请不要将生成的 `plhs` `mxArray` 指针存储在 MEX 函数完成后持续存在的任何 S 函数块状态中。`mexCallMATLAB` 的输出具有临时作用域，并在 MEX 函数调用结束时自动销毁。
- 使用 `mexCallMATLAB` 可能会生成类型为 `mxUNKNOWN_CLASS` 的对象。例如，此函数返回两个变量，但只为其中一个赋值。

```
function [a,b] = foo(c)
a = 2*c;
```

如果您随后使用 `mexCallMATLAB` 调用 `foo`，则未赋值的输出变量现在是 `mxUNKNOWN_CLASS` 类型。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexcallmatlab.c
- mexevalstring.c
- mexcallmatlabwithtrap.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- sincall.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcreatecellmatrix.c
- mxisclass.c

#### 提示

- MATLAB 为 `mexCallMATLAB` 中的 `plhs` 分配动态内存来存储数组。当你退出 MEX 函数时，MATLAB 会自动释放这些动态内存。但是，如果堆空间紧张，请在用完 `plhs` 中的数组后调用 `mxDestroyArray`。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

"feval"（第 1-136 页） | `mexFunction` | `mexCallMATLABWithTrap` | `mexEvalString` | `mxDestroyArray`

### mexCallMATLAB (Fortran)

调用 MATLAB 函数、用户定义函数或 MEX 文件

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mexCallMATLAB(nlhs, plhs, nrhs, prhs, functionName)
integer*4 nlhs, nrhs
mwPointer plhs(*), prhs(*)
character*(*) functionName
```

#### 参数

nlhs
输出参数的数量。必须小于或等于 50。

plhs
指向输出参数的指针数组

> **注意** `mexCallMATLAB` 的 `plhs` 参数与 `mexFunction` 的 `plhs` 不同。不要销毁 `mexFunction` 返回在 `plhs` 中的 `mxArray`。

nrhs
输入参数的数量。必须小于或等于 50。

prhs
指向输入参数的指针数组

functionName
包含要调用的 MATLAB 内置函数、运算符、用户定义函数或 MEX 函数名称的字符串。
如果 `functionName` 是一个运算符，请将运算符放在一对单引号内，例如 `'+'`。

#### 返回值

成功时返回 0，不成功时返回非零值。

#### 描述

调用 `mexCallMATLAB` 来调用内部 MATLAB 数值函数、MATLAB 运算符、用户定义函数或其他 MEX 文件。`mexCallMATLAB` 和 `mexEvalString` 都执行 MATLAB 命令。使用 `mexCallMATLAB` 将结果（左侧参数）返回给 MEX 函数。`mexEvalString` 函数不会向 MEX 函数返回值。

有关传递给 `functionName` 的输入和输出参数的完整描述，请参阅 `mexFunction`。

#### 错误处理

如果 `functionName` 检测到错误，MATLAB 将终止 MEX 文件并将控制权返回给 MATLAB 提示符。要捕获错误，请使用 `mexCallMATLABWithTrap` 函数。

#### 限制

- 避免在 Simulink S 函数中使用 `mexCallMATLAB` 函数。如果使用，请不要将生成的 `plhs` `mxArray` 指针存储在任何在 MEX 函数结束后仍然存在的 S 函数块状态中。`mexCallMATLAB` 的输出具有临时作用域，并在 MEX 函数调用结束时自动销毁。
- 使用 `mexCallMATLAB` 可能会生成类型为 `mxUNKNOWN_CLASS` 的对象。例如，此函数返回两个变量，但只为其中一个赋值。

```matlab
function [a,b] = foo(c)
a = 2*c;
```

如果你随后使用 `mexCallMATLAB` 调用 `foo`，未赋值的输出变量现在是 `mxUNKNOWN_CLASS` 类型。

#### 示例

参见 `matlabroot/extern/examples/refbook` 中的这些示例：

- `sincall.F`

参见 `matlabroot/extern/examples/mx` 中的这些示例：

- `mxcreatecellmatrixf.F`

#### 提示

- MATLAB 为 `mexCallMATLAB` 中的 `plhs` 分配动态内存来存储数组。当你退出 MEX 文件时，MATLAB 会自动释放这些动态内存。但是，如果堆空间紧张，请在用完 `plhs` 中的数组后调用 `mxDestroyArray`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mexFunction` | `mexCallMATLABWithTrap` | `mexEvalString` | `mxDestroyArray`

### mexCallMATLABWithTrap (C 和 Fortran)

调用 MATLAB 函数、用户定义函数或 MEX 文件并捕获错误信息

#### C 语法

```
#include "mex.h"
mxArray *mexCallMATLABWithTrap(int nlhs, mxArray *plhs[], int nrhs,
    mxArray *prhs[], const char *functionName);
```

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mexCallMATLABWithTrap(nlhs, plhs, nrhs, prhs, functionName)
integer*4 nlhs, nrhs
mwPointer plhs(*), prhs(*)
character*(*) functionName
```

#### 描述

`mexCallMATLABWithTrap` 函数执行与 `mexCallMATLAB` 相同的功能。但是，如果 MATLAB 在执行 `functionName` 时检测到错误，MATLAB 会将控制权返回给 MEX 文件中紧接在调用 `mexCallMATLABWithTrap` 之后的那一行。

#### 输入参数

**nlhs — 输出参数的数量**
`int`

预期的输出 `mxArray` 数量，指定为小于或等于 50 的整数。

**plhs — MATLAB 数组**
`mxArray*`

指向 `mxArray` 输出参数的指针数组。

> **注意** `mexCallMATLAB` 的 `plhs` 参数与 `mexFunction` 的 `plhs` 不同。不要销毁 `mexFunction` 返回在 `plhs` 中的 `mxArray`。

**nrhs — 输入参数的数量**
`int`

输入 `mxArray` 的数量，指定为小于或等于 50 的整数。

**prhs — MATLAB 数组**
`mxArray*`

指向 `mxArray` 输入参数的指针数组。

**functionName — MATLAB 函数名**
`const char*`

要调用的 MATLAB 内置函数、运算符、用户定义函数或 MEX 函数的名称，指定为 `const char*`。

如果 `functionName` 是一个运算符，请将运算符放在一对单引号内，例如 `'+'.`

#### 输出参数

**ME — 异常**
`mxArray* | mwPointer | NULL`

如果没有发生错误，则为 `NULL`。否则，返回一个指针，在 C 中指定为 `mxArray*`，在 Fortran 中指定为 `mwPointer`，其类为 `MException`。有关 `MException` 的信息，请参阅“响应异常”。

#### 版本历史

在 R2008b 中引入

#### 另请参阅

`mexCallMATLAB` | `MException`

**主题**
“响应异常”
“MEX 文件中临时数组的自动清理”

### mexErrMsgIdAndTxt (C 和 Fortran)

显示带有标识符的错误消息并返回到 MATLAB 提示符

#### C 语法

```
#include "mex.h"
void mexErrMsgIdAndTxt(const char *errorid,
    const char *errormsg, ...);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mexErrMsgIdAndTxt(errorid, errormsg)
character*(*) errorid, errormsg
```

#### 参数

errorid
    包含 MATLAB 消息标识符的字符串。有关创建标识符的信息，请参阅 `MException`。

errormsg
    要显示的字符串，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。在 C 中，该函数支持 UTF-8 或本地代码页 (LCP) 编码，并且字符串可以包含 ANSI® C `printf` 函数使用的转换规范。消息文本和转换参数的编码必须相同。

...
    在 C 中，消息中使用的任何参数。每个参数必须有一个对应的转换规范。请参阅您的 C 文档中的 `printf` 转换表。

#### 描述

`mexErrMsgIdAndTxt` 函数将错误消息写入 MATLAB 窗口。有关更多信息，请参阅使用消息标识符的 `error` 函数语法语句。错误消息打印后，MATLAB 终止 MEX 文件并将控制权返回给 MATLAB 提示符。

调用 `mexErrMsgIdAndTxt` 不会从内存中清除 MEX 文件。因此，`mexErrMsgIdAndTxt` 不会调用通过 `mexAtExit` 注册的函数。

如果你的应用程序调用了 `mxAlloc` 或 `mxCreate*` 例程之一来分配内存，`mexErrMsgIdAndTxt` 会自动释放分配的内存。

> 注意 如果你在使用 `mexErrMsgIdAndTxt` 时收到警告，可能存在内存管理兼容性问题。有关更多信息，请参阅“内存管理问题”。

#### 备注

除了 `errorid` 和 `errormsg`，`mexErrMsgIdAndTxt` 函数还会确定错误发生的位置，并显示以下信息。例如，在函数 `foo` 中，`mexErrMsgIdAndTxt` 显示：

Error using foo

如果你使用 MinGW-w64 编译器编译 MEX 文件，请参阅“使用 MinGW-w64 编译 C/C++ MEX 文件的故障排除和限制”主题中的异常处理限制。

#### 示例

参见 `matlabroot/extern/examples/refbook` 中的这些示例：

- arrayFillGetPr.c
- matrixDivide.c
- timestwo.F
- xtimesy.F

##### 验证 char 输入

以下代码片段检查输入参数 `prhs[0]` 是否为字符串。如果不是，代码会显示警告。如果读取输入字符串时出错，代码会显示错误消息并终止 MEX 文件。

```c
char *buf;
int buflen;

// 初始化变量

if (mxIsChar(prhs[0])) {
    if (mxGetString(prhs[0], buf, buflen) == 0) {
        mexPrintf("The input string is:  %s\n", buf);
    }
    else {
        mexErrMsgIdAndTxt("MyProg:ConvertString",
            "Could not convert string data.");
        // 退出 MEX 文件
    }
}
else {
    mexWarnMsgIdAndTxt("MyProg:InputString",
        "Input should be a string to print properly.");
}

// 继续处理
```

#### 版本历史

**在 R2006a 之前引入**

**R2020b：添加了 UTF-8 支持**

## mexErrMsgIdAndTxt

`mexErrMsgIdAndTxt` 函数除了支持向后兼容的 LCP 编码字符串外，还接受 UTF-8 编码的数据。

#### 另请参阅

`mexWarnMsgIdAndTxt` | `error`

#### 主题

- "类析构函数的内存注意事项"
- "使用 MinGW-w64 编译 C/C++ MEX 文件的故障排除和限制"

### mexErrMsgTxt（C 和 Fortran）

显示错误消息并返回到 MATLAB 提示符

> **注意** 不推荐使用 `mexErrMsgTxt`。请改用 `mexErrMsgIdAndTxt`。

#### C 语法

```c
#include "mex.h"
void mexErrMsgTxt(const char *errormsg);
```

#### Fortran 语法

```fortran
subroutine mexErrMsgTxt(errormsg)
character*(*) errormsg
```

#### 参数

`errormsg`
    包含要显示的错误消息的字符串

#### 说明

`mexErrMsgTxt` 将错误消息写入 MATLAB 窗口。错误消息打印后，MATLAB 终止 MEX 文件并将控制权返回给 MATLAB 提示符。

调用 `mexErrMsgTxt` 不会从内存中清除 MEX 文件。因此，`mexErrMsgTxt` 不会调用通过 `mexAtExit` 注册的函数。

如果你的应用程序调用了 `mxMalloc` 或 `mxCreate*` 例程之一来分配内存，`mexErrMsgTxt` 会自动释放已分配的内存。

> **注意** 如果在使用 `mexErrMsgTxt` 时收到警告，你可能存在内存管理兼容性问题。有关更多信息，请参阅“内存管理问题”。

#### 备注

除了 `errormsg` 之外，`mexErrMsgTxt` 函数还会确定错误发生的位置，并显示以下信息。如果在函数 `foo` 中发生标签为 `Print my error message` 的错误，`mexErrMsgTxt` 将显示：

```
Error using foo
Print my error message
```

#### 另请参阅

`mexErrMsgIdAndTxt`, `mexWarnMsgIdAndTxt`

### mexEvalString（C）

在调用者工作区中执行 MATLAB 命令

#### C 语法

```c
#include "mex.h"
int mexEvalString(const char *command);
```

#### 说明

> **注意** 要使用现代 C++ 特性和 "MATLAB Data API for C++" 编写 MEX 函数，请参阅 "编写可从 MATLAB 调用的 C++ 函数（MEX 文件）"。

调用 `mexEvalString` 以在调用者的工作区中执行 MATLAB 命令。

`mexEvalString` 和 `mexCallMATLAB` 都执行 MATLAB 命令。使用 `mexCallMATLAB` 将结果（左侧参数）返回给 MEX 函数。`mexEvalString` 函数不会向 MEX 函数返回值。

命令字符串中等号右侧出现的所有参数必须是调用者工作区的当前变量。不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 `i`、`j`、`mode`、`char`、`size` 或 `path`。要确定特定名称是否与 MATLAB 函数关联，请使用 `which` 函数。有关更多信息，请参阅“变量名”。

#### 输入参数

**command — MATLAB 命令名称**
`const char*`

要执行的 MATLAB 命令的名称，指定为 `const char*`。该函数支持 UTF-8 字符。

#### 输出参数

**Status — 状态**
`int`

如果成功，函数返回 0；如果发生错误，则返回 1。

#### 错误处理

如果 `command` 检测到错误，则 MATLAB 将控制权返回给 MEX 函数，`mexEvalString` 返回 1。要捕获错误，请使用 `mexEvalStringWithTrap` 函数。

#### 示例

请参阅 `matlabroot`/extern/examples/mex 中的以下示例：

- `mexevalstring.c`

#### 版本历史记录

**在 R2006a 之前引入**

**R2020b：添加了 UTF-8 支持**

`mexEvalString` 函数除了支持向后兼容的 LCP 编码字符串外，还接受 UTF-8 编码的数据。

#### 另请参阅

`mexCallMATLAB` | `mexEvalStringWithTrap` | "eval"（第 1-140 页）

### mexEvalString（Fortran）

在调用者工作区中执行 MATLAB 命令

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mexEvalString(command)
character*(*) command
```

#### 参数

`command`
    包含要执行的 MATLAB 命令的字符串

#### 返回值

如果成功，返回 0；如果发生错误，则返回 1。

#### 说明

调用 `mexEvalString` 以在调用者的工作区中执行 MATLAB 命令。

`mexEvalString` 和 `mexCallMATLAB` 都执行 MATLAB 命令。使用 `mexCallMATLAB` 将结果（左侧参数）返回给 MEX 函数。`mexEvalString` 函数不会向 MEX 函数返回值。

命令字符串中等号右侧出现的所有参数必须是调用者工作区的当前变量。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 `i`、`j`、`mode`、`char`、`size` 或 `path`。要确定特定名称是否与 MATLAB 函数关联，请使用 `which` 函数。有关更多信息，请参阅“变量名”。

#### 错误处理

如果 `command` 检测到错误，则 MATLAB 将控制权返回给 MEX 文件，`mexEvalString` 返回 1。要捕获错误，请使用 `mexEvalStringWithTrap` 函数。

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

`mexCallMATLAB` | `mexEvalStringWithTrap`

### mexEvalStringWithTrap（C 和 Fortran）

在调用者工作区中执行 MATLAB 命令并捕获错误信息

#### C 语法

```c
#include "mex.h"
mxArray *mexEvalStringWithTrap(const char *command);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mexEvalStringWithTrap(command)
character*(*) command
```

#### 说明

`mexEvalStringWithTrap` 函数执行与 `mexEvalString` 相同的功能。但是，如果 MATLAB 在执行 `command` 时检测到错误，MATLAB 会将控制权返回到 MEX 文件中紧接在调用 `mexEvalStringWithTrap` 之后的行。

#### 输入参数

**command — MATLAB 命令名称**
`const char* | character*(*)`

要执行的 MATLAB 命令的名称，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。在 C 中，该函数支持 UTF-8 字符。

#### 输出参数

**ME — 异常**
`mxArray* | mwPointer | NULL`

如果未发生错误，则为 NULL。否则，返回一个指针，在 C 中指定为 `mxArray*`，在 Fortran 中指定为 `mwPointer`，其类为 `MException`。有关 `MException` 的信息，请参阅“响应异常”。

#### 版本历史记录

**在 R2006a 之前引入**

**R2020b：添加了 UTF-8 支持**

`mexEvalStringWithTrap` 函数除了支持向后兼容的 LCP 编码字符串外，还接受 UTF-8 编码的数据。

#### 另请参阅

`mexEvalString` | `MException` | `mexCallMATLAB`

## 1 API 参考

**主题**
"响应异常"

### mexFunction（C）

使用 C 矩阵 API 构建的 C/C++ MEX 函数的入口点

#### C 语法

```c
#include "mex.h"
void mexFunction(int nlhs, mxArray *plhs[], int nrhs,
    const mxArray *prhs[])
```

#### 说明

> **注意** 要使用现代 C++ 特性和 "MATLAB Data API for C++" 编写 MEX 函数，请参阅 "编写可从 MATLAB 调用的 C++ 函数（MEX 文件）"。

`mexFunction` 不是你调用的例程。相反，`mexFunction` 是每个 MEX 函数所需的 C 语言网关函数的名称。当你调用 MEX 函数时，MATLAB 会查找并加载同名的相应 MEX 函数。然后，MATLAB 在 MEX 函数中搜索名为 `mexFunction` 的符号。如果找到，它将使用 `mexFunction` 符号的地址调用 MEX 函数。如果在 MEX 函数内部找不到名为 `mexFunction` 的例程，MATLAB 会显示错误消息。

当你调用 MEX 函数时，MATLAB 会自动用调用参数填充 `nlhs`、`plhs`、`nrhs` 和 `prhs`。在 MATLAB 语言的语法中，函数通常具有以下形式：

```matlab
[a,b,c,...] = fun(d,e,f,...)
```

其中 `...` 表示更多相同格式的项。`a,b,c...` 是左侧输出参数，`d,e,f...` 是右侧输入参数。参数 `nlhs` 和 `nrhs` 分别包含左侧和右侧参数的数量。`prhs` 是一个 `mxArray` 指针数组，其长度为 `nrhs`。`plhs` 是一个长度为 `nlhs` 的数组，你的函数必须为输出 mxArrays 设置指针。

> **注意** 即使 `nlhs = 0`，也可以返回输出值，这对应于在 `ans` 变量中返回结果。

要尝试传递输入参数，请按照 "MEX 函数源代码示例表" 中的说明构建 `mexfunction.c` 示例。

#### 输入参数

**nlhs — 输出参数数量**
`int`

预期的 `mxArray` 输出参数数量，指定为整数。

**plhs — MATLAB 数组**
`mxArray*`

## 1 API 参考

指向预期 mxArray 输出参数的指针数组。

**nrhs — 输入参数数量**
`int`

输入 mxArray 的数量，指定为整数。

**prhs — MATLAB 数组**
`const mxArray*`

指向 mxArray 输入参数的指针数组。请勿在你的 MEX 文件中修改任何 prhs 值。更改这些只读 mxArray 中的数据可能会产生不良副作用。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- `mexfunction.c`

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`matlab::mex::Function`

**主题**
"C MEX 文件的组成部分"
"编写可从 MATLAB 调用的 C 函数 (MEX 文件)"
"C 矩阵 API"

### mexFunction (Fortran)

Fortran MEX 函数的入口点

#### Fortran 语法

```
#include "fintrf.h"
subroutine mexFunction(nlhs, plhs, nrhs, prhs)
integer nlhs, nrhs
mwPointer plhs(*), prhs(*)
```

#### 参数

nlhs
预期输出 mxArray 的数量

plhs
指向预期输出 mxArray 的指针数组

nrhs
输入 mxArray 的数量

prhs
指向输入 mxArray 的指针数组。请勿在你的 MEX 文件中修改任何 prhs 值。更改这些只读 mxArray 中的数据可能会产生不良副作用。

#### 描述

mexFunction 不是你调用的例程。相反，mexFunction 是 Fortran 中每个 MEX 函数都需要的网关子程序的名称。有关更多信息，请参阅“Fortran MEX 文件的组成部分”。当你调用 MEX 函数时，MATLAB 会查找并加载同名的相应 MEX 函数。然后，MATLAB 在 MEX 函数中搜索名为 mexFunction 的符号。如果找到，它将使用 mexFunction 符号的地址调用 MEX 函数。如果在 MEX 函数内部找不到名为 mexFunction 的例程，MATLAB 将显示错误消息。

当你调用 MEX 函数时，MATLAB 会自动用调用参数填充 nlhs、plhs、nrhs 和 prhs。在 MATLAB 语言的语法中，函数通常具有以下形式：

```
[a,b,c,...] = fun(d,e,f,...)
```

其中 ... 表示更多相同格式的项。a,b,c... 是左侧输出参数，d,e,f... 是右侧输入参数。参数 nlhs 和 nrhs 分别包含左侧和右侧参数的数量。prhs 是一个 mxArray 指针数组，其长度为 nrhs。plhs 是一个长度为 nlhs 的数组，你的函数必须为输出 mxArray 设置指针。

> 注意 即使 nlhs = 0，也可以返回输出值，这对应于在 ans 变量中返回结果。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- mexlockf.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

**主题**
"Fortran MEX 文件的组成部分"
"编写可从 MATLAB 调用的 Fortran 函数 (MEX 文件)"
"Fortran 矩阵 API"
"Fortran MEX API"

### mexFunctionName (C 和 Fortran)

当前 MEX 函数的名称

#### C 语法

```
#include "mex.h"
const char *mexFunctionName(void);
```

#### Fortran 语法

```
#include "fintrf.h"
character*(*) mexFunctionName()
```

#### 描述

mexFunctionName 返回当前 MEX 函数的名称。

#### 输出参数

**fName — MEX 函数名称**
`const char* | character*(*)`

当前 MEX 函数名称，在 C 中作为 `const char*` 返回，在 Fortran 中作为 `character*(*)` 返回。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexgetarray.c

#### 版本历史

**在 R2006a 之前引入**

### mexGet (C)

指定图形属性的值

> **注意** 请勿使用 `mexGet`。请改用 `mxGetProperty`。

#### C 语法

```
#include "mex.h"
const mxArray *mexGet(double handle, const char *property);
```

#### 参数

- **handle**: 特定图形对象的句柄
- **property**: 图形属性

#### 返回值

成功时返回指定图形对象中指定属性的值。失败时返回 NULL。请勿修改 `mexGet` 的返回参数。更改 `const`（只读）`mxArray` 中的数据可能会产生不良副作用。

#### 描述

调用 `mexGet` 以获取某个图形对象的属性值。`mexGet` 是 MATLAB `get` 函数的 API 等效项。要设置图形属性值，请调用 `mexSet`。

#### 另请参阅

`mxGetProperty`, `mxSetProperty`

### mexGetVariable (C)

从指定工作区复制变量

#### C 语法

```
#include "mex.h"
mxArray *mexGetVariable(const char *workspace, const char
    *varname);
```

#### 描述

> **注意** 要使用现代 C++ 特性和“MATLAB Data API for C++”编写 MEX 函数，请参阅“编写可从 MATLAB 调用的 C++ 函数 (MEX 文件)”。

调用 `mexGetVariable` 以获取指定变量的副本。返回的 `mxArray` 包含该变量在另一个工作区中所有数据和特性的副本。对返回的 `mxArray` 的修改不会影响工作区中的变量，除非你使用 `mexPutVariable` 将副本写回工作区。

使用 `mxDestroyArray` 在完成使用后销毁此例程创建的 `mxArray`。

#### 输入参数

**workspace — 工作区**
`const char*`

`mexGetVariable` 搜索 `varname` 的工作区，指定为 `const char*`。可能的值为：

| 值 | 描述 |
| :--- | :--- |
| `base` | 在基础工作区中搜索变量。 |
| `caller` | 在调用者工作区中搜索变量。 |
| `global` | 在全局工作区中搜索变量。 |

**varname — 变量名称**
`const char*`

要复制的变量的名称，指定为 `const char*`。

#### 输出参数

**var — 变量的副本**
`mxArray*`

变量的副本，指定为 `mxArray*`。函数失败时返回 `NULL`。失败的一个常见原因是指定的变量当前不在工作区中。也许该变量曾经在工作区中，但已被清除。

#### 示例

请参阅 `matlabroot`/extern/examples/mex 中的以下示例：

- mexgetarray.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mexGetVariablePtr | mexPutVariable | mxDestroyArray | 第 1-142 页上的 "getVariable"

### mexGetVariable (Fortran)

从指定工作区复制变量

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mexGetVariable(workspace, varname)
character*(*) workspace, varname
```

#### 参数

workspace
指定 `mexGetVariable` 搜索数组 `varname` 的位置。可能的值为：

| 值 | 描述 |
| :--- | :--- |
| `base` | 在基础工作区中搜索变量。 |
| `caller` | 在调用者工作区中搜索变量。 |
| `global` | 在全局工作区中搜索变量。 |

varname
要复制的变量的名称

#### 返回值

成功时返回变量的副本。失败时返回 0。失败的一个常见原因是指定的变量当前不在工作区中。也许该变量曾经在工作区中，但已被清除。

#### 描述

调用 `mexGetVariable` 以获取指定变量的副本。返回的 `mxArray` 包含该变量在另一个工作区中所有数据和特性的副本。对返回的 `mxArray` 的修改不会影响工作区中的变量，除非你使用 `mexPutVariable` 将副本写回工作区。

使用 `mxDestroyArray` 在完成使用后销毁此例程创建的 `mxArray`。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mexGetVariablePtr` | `mexPutVariable` | `mxDestroyArray`

### mexGetVariablePtr (C 和 Fortran)

指向另一个工作区中变量的只读指针

#### C 语法

```
#include "mex.h"
const mxArray *mexGetVariablePtr(const char *workspace,
    const char *varname);
```

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mexGetVariablePtr(workspace, varname)
character*(*) workspace, varname
```

#### 描述

调用 mexGetVariablePtr 以获取指向指定变量 varname 的只读指针，该指针指向你的 MEX 文件工作区。此命令对于检查 mxArray 的数据和特性非常有用。如果你想更改数据或特性，请使用 mexGetVariable（以及 mexPutVariable）而不是 mexGetVariablePtr。

如果你只想检查数据或特性，mexGetVariablePtr 提供了更优的性能，因为调用者只想传递一个指向数组的指针。

#### 输入参数

**workspace — 工作区名称**
`const char* | character*(*)`

你希望 mexGetVariablePtr 搜索的工作区名称，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。可能的值为：

- **base** — 在基础工作区中搜索变量。
- **caller** — 在调用者工作区中搜索变量。
- **global** — 在全局工作区中搜索变量。

**varname — 变量名称**
`const char* | character*(*)`

另一个工作区中变量的名称，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。这是一个变量名称，而不是 mxArray 指针。

#### 输出参数

**mxArray — mxArray 指针**
`const mxArray* | mwPointer | NULL`

## mexGetVariablePtr（C 和 Fortran）

成功时返回指向 mxArray 的只读指针，在 C 中为 `const mxArray*`，在 Fortran 中为 `mwPointer`。失败时在 C 中返回 `NULL`，在 Fortran 中返回 `0`。

> **注意** `mexGetVariablePtr` 返回一个指向 MATLAB 工作区拥有的 `const mxArray` 的指针，且必须仅在 MEX 函数内部使用。不要存储该指针以便在 MEX 函数返回 MATLAB 后使用。同样，如果你的 MEX 函数调用了 `mexCallMATLAB`，请不要在调用 MATLAB 后使用该变量指针。

#### 限制

- 如果你在 Simulink S 函数中使用此函数，请不要将生成的 `plhs` mxArray 指针存储在任何在 MEX 函数结束后仍然存在的 S 函数块状态中。此函数的输出具有临时作用域，并在 MEX 函数调用结束时自动销毁。

#### 版本历史记录

**在 R2006a 之前引入**

#### 另请参阅

mexGetVariable

### mexIsLocked（C 和 Fortran）

确定 MEX 文件是否被锁定

#### C 语法

```
#include "mex.h"
bool mexIsLocked(void);
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mexIsLocked()
```

#### 说明

调用 mexIsLocked 以确定 MEX 文件是否被锁定。默认情况下，MEX 文件是未锁定的，这意味着你可以随时清除 MEX 文件。

要解锁 MEX 文件，请调用 mexUnlock。

#### 输出参数

**res — 状态**
`bool | integer*4`

状态，如果 MEX 文件被锁定，则返回 `true`（在 C 中为逻辑 1，在 Fortran 中为 `integer*4` 1）。如果文件未解锁，则返回 `false`（在 C 中为逻辑 0，在 Fortran 中为 `integer*4` 0）。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexlock.c
- mexlockf.F

#### 另请参阅

`mexLock` | `mexMakeArrayPersistent` | `mexMakeMemoryPersistent` | `mexUnlock` | `clear`

### mexLock（C 和 Fortran）

防止从内存中清除 MEX 文件

#### C 语法

```
#include "mex.h"
void mexLock(void);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mexLock()
```

#### 说明

默认情况下，MEX 文件是未锁定的，这意味着你可以随时清除它们。调用 `mexLock` 以禁止清除 MEX 文件。

要解锁 MEX 文件，请调用 `mexUnlock`。不要使用 `munlock` 函数。

`mexLock` 会增加一个锁定计数。如果你调用了 n 次 `mexLock`，则需要调用 n 次 `mexUnlock` 才能解锁你的 MEX 文件。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexlock.c
- mexlockf.F

#### 另请参阅

`mexIsLocked`, `mexMakeArrayPersistent`, `mexMakeMemoryPersistent`, `mexUnlock`, `clear`

### mexMakeArrayPersistent（C 和 Fortran）

使数组在 MEX 文件完成后持续存在

#### C 语法

```
#include "mex.h"
void mexMakeArrayPersistent(mxArray *pm);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mexMakeArrayPersistent(pm)
mwPointer pm
```

#### 说明

默认情况下，由 mxCreate* 函数分配的 mxArray 不是持久的。MATLAB 内存管理工具会在 MEX 函数完成时自动释放非持久的 mxArray。如果你希望 mxArray 在 MEX 函数的多次调用中持续存在，请调用 mexMakeArrayPersistent 函数。

> **警告** 不要将使用 `mexMakeArrayPersistent` 函数创建的数组分配给 MEX 文件的 `plhs` 输出参数。

> **注意** 如果你创建了一个持久的 mxArray，你有责任在 MEX 文件被清除时使用 `mxDestroyArray` 销毁它。如果你不销毁持久的 mxArray，MATLAB 会发生内存泄漏。请参阅 `mexAtExit` 以了解如何注册一个在 MEX 文件被清除时调用的函数。请参阅 `mexLock` 以了解如何锁定你的 MEX 文件，使其永远不会被清除。

#### 输入参数

**pm — 指向 mxArray 的指针**
`mxArray * | mwPointer`

指向由 mxCreate* 函数创建的 mxArray 的指针，在 C 中指定为 `mxArray *`，在 Fortran 中指定为 `mwPointer`。

#### 另请参阅

mexAtExit, mxDestroyArray, mexLock, mexMakeMemoryPersistent, 以及 mxCreate* 函数

#### 版本历史记录

在 R2006a 之前引入

### mexMakeMemoryPersistent（C 和 Fortran）

使 MATLAB 分配的内存在 MEX 函数完成后持续存在

#### C 语法

```
#include "mex.h"
void mexMakeMemoryPersistent(void *ptr);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mexMakeMemoryPersistent(ptr)
mwPointer ptr
```

#### 说明

默认情况下，由 MATLAB 分配的内存是非持久的，因此在 MEX 函数完成时会自动释放。如果你希望内存持续存在，请调用 mexMakeMemoryPersistent。

> **注意** 如果你创建了持久内存，你有责任在 MEX 函数被清除时释放它。如果你不释放内存，MATLAB 会发生内存泄漏。要释放内存，请使用 mxFree。请参阅 mexAtExit 以了解如何注册一个在 MEX 函数被清除时调用的函数。请参阅 mexLock 以了解如何锁定你的 MEX 函数，使其永远不会被清除。

#### 输入参数

**ptr — 指向内存的指针**
`mxArray * | mwPointer`

指向由 MATLAB 内存分配例程之一分配的内存起始位置的指针，在 C 中指定为 `mxArray *`，在 Fortran 中指定为 `mwPointer`。

#### 另请参阅

mexAtExit, mexLock, mexMakeArrayPersistent, mxCalloc, mxFree, mxMalloc, mxRealloc

#### 版本历史记录

**在 R2006a 之前引入**

### mexPrintf（C 和 Fortran）

ANSI C PRINTF 风格的输出例程

#### C 语法

```
#include "mex.h"
int mexPrintf(const char *message, ...);
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mexPrintf(message)
character*(*) message
```

#### 说明

此例程在屏幕上和日志文件中（如果日志正在使用）打印字符串。它提供了一个对已链接在 MATLAB 软件内部的标准 C `printf` 例程的回调，从而避免将整个 `stdio` 库链接到你的 MEX 文件中。

在 C MEX 文件中，调用 `mexPrintf` 而不是 `printf` 来显示字符串。

> **注意** 如果你想在消息中使用字面量 %，请在消息字符串中使用 %%，因为 % 对 `printf` 具有特殊含义。不这样做会导致不可预测的结果。

#### 输入参数

**message — 要显示的字符串**
`const char*` | `character*(*)`

要显示的字符串，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。在 C 中，该函数支持 UTF-8 或本地代码页（LCP）编码，并且字符串可以包含 ANSI C `printf` 函数使用的转换规范。消息文本和转换参数的编码必须相同。

**... — 转换参数**
`const char*`

在 C 中，消息中使用的任何参数。每个参数必须有一个对应的转换规范。请参阅你的 C 文档中的 `printf` 转换表。

#### 输出参数

**res — 字符数**
`int` | `integer*4`

打印的字符数，包括使用反斜杠代码（如 `\n` 和 `\b`）指定的字符，在 C 中返回为 `int`，在 Fortran 中返回为 `integer*4`。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- mexfunction.c

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- phonebook.c

#### 版本历史记录

**R2020b：添加了 UTF-8 支持**

mexPrintf 函数除了支持 LCP 编码的字符串以保持向后兼容性外，现在还接受 UTF-8 编码的数据。

#### 另请参阅

sprintf | mexErrMsgIdAndTxt | mexWarnMsgIdAndTxt

### mexPutVariable（C）

将 MEX 函数中的数组放入指定的工作区

#### C 语法

```
#include "mex.h"
int mexPutVariable(const char *workspace, const char *varname,
    const mxArray *pm);
```

#### 说明

> **注意** 要使用现代 C++ 特性和“MATLAB Data API for C++”编写 MEX 函数，请参阅“编写可从 MATLAB 调用的 C++ 函数（MEX 文件）”。

调用 `mexPutVariable` 以将指针 `pm` 处的 `mxArray` 从你的 MEX 函数复制到指定的工作区。MATLAB 将 `varname` 分配给复制到工作区中的 `mxArray`。

`mexPutVariable` 使数组可被其他实体访问，例如 MATLAB、用户定义函数或其他 MEX 函数。

如果指定的工作区中存在同名变量，`mexPutVariable` 会用新的 `mxArray` 的内容覆盖该变量的先前内容。例如，假设 MATLAB 工作区将变量 `Peaches` 定义为：

```
Peaches
1       2       3       4
```

并且你调用 `mexPutVariable` 将 `Peaches` 复制到同一工作区：

```
mexPutVariable("base", "Peaches", pm)
```

`mexPutVariable` 传递的值将替换 `Peaches` 的旧值。

#### 输入参数

**workspace — 数组作用域**
`const char*`

要复制的数组的作用域，指定为 `const char*`。可能的值为：

- `base` — 将 `mxArray` 复制到基础工作区。
- `caller` — 将 `mxArray` 复制到调用者工作区。
- `global` — 将 `mxArray` 复制到全局变量列表。

**varname — 变量名**
`const char*`

工作区中 `mxArray` 的名称，指定为 `const char*`。

### mexPutVariable (Fortran)

将数组从 MEX 函数复制到指定工作区

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mexPutVariable(workspace, varname, pm)
character*(*) workspace, varname
mwPointer pm
```

#### 参数

workspace
指定要复制的数组的作用域。workspace 的值包括：
- base 将 mxArray 复制到基础工作区。
- caller 将 mxArray 复制到调用者工作区。
- global 将 mxArray 复制到全局变量列表。

varname
工作区中 mxArray 的名称

pm
指向 mxArray 的指针

#### 返回值

成功时返回 0；失败时返回 1。失败的一个可能原因是 pm 为 0。

#### 说明

调用 `mexPutVariable` 可将指针 `pm` 处的 mxArray 从你的 MEX 函数复制到指定的工作区。MATLAB 软件会为接收工作区中复制的 mxArray 分配名称 `varname`。

`mexPutVariable` 使数组可被其他实体访问，例如 MATLAB、用户定义函数或其他 MEX 函数。

如果指定工作区中存在同名变量，`mexPutVariable` 会用新 mxArray 的内容覆盖该变量的先前内容。例如，假设 MATLAB 工作区定义了变量 `Peaches`：

```
Peaches
1 2 3 4
```

而你调用 `mexPutVariable` 将 `Peaches` 复制到同一工作区：

```
mexPutVariable("base", "Peaches", pm)
```

`mexPutVariable` 传递的值将替换 `Peaches` 的旧值。

不要使用 MATLAB 函数名作为变量名。与函数名冲突的常见变量名包括 `i`、`j`、`mode`、`char`、`size` 或 `path`。要确定特定名称是否与 MATLAB 函数关联，请使用 `which` 函数。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mexGetVariable`

### mexSet (C)

设置指定图形属性的值

> **注意** 不要使用 `mexSet`。请改用 `mxSetProperty`。

#### C 语法

```c
#include "mex.h"
int mexSet(double handle, const char *property,
    mxArray *value);
```

#### 说明

调用 `mexSet` 可设置某个图形对象属性的值。`mexSet` 是 MATLAB `set` 函数的 API 等效项。要获取图形属性的值，请调用 `mexGet`。

#### 输入参数

**handle — 图形对象句柄**
`double`

图形对象句柄，指定为 double 类型。

**property — 图形属性名称**
`const char*`

图形属性名称，指定为 `const char*` 类型。

**value — 属性值**
`mxArray*`

属性值，指定为指向 mxArray 的指针。

#### 输出参数

**status — 状态**
`int`

状态，成功时返回 0。失败时返回 1。失败的可能原因包括：

- 指定了不存在的属性。
- 指定了该属性的非法值，例如，为数值属性指定了字符串值。

#### 另请参阅

`mxGetProperty`, `mxSetProperty`

### mexSetTrapFlag (C 和 Fortran)

（已移除）控制 MEXCALLMATLAB 对错误的响应

> **注意** mexSetTrapFlag 已被移除。请改用 mexCallMATLABWithTrap。更多信息，请参阅“兼容性注意事项”。

#### C 语法

```c
#include "mex.h"
void mexSetTrapFlag(int trapflag);
```

#### Fortran 语法

```fortran
subroutine mexSetTrapFlag(trapflag)
integer*4 trapflag
```

#### 参数

trapflag
控制标志。

- 0 - 出错时，控制权返回到 MATLAB 提示符。
- 1 - 出错时，控制权返回到你的 MEX 文件。

#### 说明

调用 `mexSetTrapFlag` 可控制 MATLAB 对 `mexCallMATLAB` 中错误的响应。

如果你不调用 `mexSetTrapFlag`，那么每当 MATLAB 在调用 `mexCallMATLAB` 时检测到错误，它会自动终止 MEX 文件并将控制权返回到 MATLAB 提示符。将 `trapflag` 设置为 0 调用 `mexSetTrapFlag` 等同于根本不调用 `mexSetTrapFlag`。

如果你调用 `mexSetTrapFlag` 并将 `trapflag` 设置为 1，那么每当 MATLAB 在调用 `mexCallMATLAB` 时检测到错误，它不会自动终止 MEX 文件。相反，MATLAB 会将控制权返回到 MEX 文件中紧接在调用 `mexCallMATLAB` 之后的那一行。然后 MEX 文件负责对错误采取适当的响应。

如果你调用 `mexSetTrapFlag`，你设置的 `trapflag` 值将保持有效，直到在该 MEX 文件内下一次调用 `mexSetTrapFlag`，或者如果没有更多对 `mexSetTrapFlag` 的调用，则直到 MEX 文件退出。如果 MEX 文件中定义的例程调用另一个 MEX 文件，MATLAB 会：

1. 保存第一个 MEX 文件中 `trapflag` 的当前值。
2. 在第二个 MEX 文件中调用 `mexCallMATLAB`，此时该文件内的 `trapflag` 初始化为 0。
3. 当第二个 MEX 文件退出时，恢复第一个 MEX 文件中保存的 `trapflag` 值。

#### 版本历史

**在 R2008b 中引入**

**R2018a：mexSetTrapFlag 已被移除**
*从 R2018a 开始的错误*

`mexCallMATLABWithTrap` 函数与 `mexCallMATLAB` 类似，允许你从 MEX 文件内部调用 MATLAB 函数。此外，`mexCallMATLABWithTrap` 允许你捕获（陷阱）错误。使用此函数进行异常处理比使用 `mexCallMATLAB` 配合 `mexSetTrapFlag` 函数更灵活。

使用 `mexSetTrapFlag` 构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mexCallMATLABWithTrap`

### mexUnlock (C 和 Fortran)

允许从内存中清除 MEX 文件

#### C 语法

```c
#include "mex.h"
void mexUnlock(void);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mexUnlock()
```

#### 说明

默认情况下，MEX 文件是未锁定的，这意味着你可以随时清除它们。调用 `mexLock` 会锁定 MEX 文件，使其无法从内存中清除。调用 `mexUnlock` 可移除锁。

`mexLock` 会增加锁计数。如果你调用了 `n` 次 `mexLock`，则需要调用 `n` 次 `mexUnlock` 才能解锁你的 MEX 文件。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- mexlock.c
- mexlockf.F

#### 另请参阅

mexIsLocked, mexLock, mexMakeArrayPersistent, mexMakeMemoryPersistent, clear

### mexWarnMsgIdAndTxt (C 和 Fortran)

带标识符的警告消息

#### C 语法

```c
#include "mex.h"
void mexWarnMsgIdAndTxt(const char *warningid,
    const char *warningmsg, ...);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mexWarnMsgIdAndTxt(warningid, warningmsg)
character*(*) warningid, warningmsg
```

#### 说明

`mexWarnMsgIdAndTxt` 函数向 MATLAB 命令提示符写入一条警告消息。显示的警告与 MATLAB `warning` 函数发出的警告相同。要控制显示或抑制的信息，请在调用 MEX 文件之前使用所需设置调用 `warning` 函数。

与 `mexErrMsgIdAndTxt` 不同，调用 `mexWarnMsgIdAndTxt` 不会终止 MEX 文件。

#### 输入参数

**warningid — 警告标识符**
`const char* | character*(*)`

包含 MATLAB 消息标识符的警告标识符，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。有关创建标识符的信息，请参阅 MException。

**warningmsg — 警告消息**
`const char* | character*(*)`

要显示的字符串，在 C 中指定为 `const char*`，在 Fortran 中指定为 `character*(*)`。在 C 中，该函数支持 UTF-8 或本地代码页 (LCP) 编码，并且字符串可以包含 ANSI C `printf` 函数使用的转换规范。消息文本和转换参数的编码必须相同。

**... — 转换参数**
`const char*`

在 C 中，消息中使用的任何参数。每个参数必须有一个对应的转换规范。有关 `printf` 转换表，请参阅你的 C 文档。

#### 另请参阅

mexErrMsgIdAndTxt, warning

#### 版本历史

在 R2006a 之前引入

R2020b：新增 UTF-8 支持

`mexWarnMsgIdAndTxt` 函数除了支持 LCP 编码字符串以保持向后兼容性外，还接受 UTF-8 编码的数据。

### mexWarnMsgTxt（C 和 Fortran）

警告消息

> **注意** 不推荐使用 `mexWarnMsgTxt`。请改用 `mexWarnMsgIdAndTxt`。

#### C 语法

```c
#include "mex.h"
void mexWarnMsgTxt(const char *warningmsg);
```

#### Fortran 语法

```fortran
subroutine mexWarnMsgTxt(warningmsg)
character*(*) warningmsg
```

#### 参数

`warningmsg`
    包含要显示的警告消息的字符串

#### 描述

`mexWarnMsgTxt` 使 MATLAB 软件显示 `warningmsg` 的内容。`mexWarnMsgTxt` 不会终止 MEX 文件。

#### 另请参阅

`mexErrMsgIdAndTxt`、`mexWarnMsgIdAndTxt`

### mwIndex（C）

用于 mxArray 索引值的 C 类型

#### 描述

`mwIndex` 是一种表示索引值（例如数组索引）的类型。使用此函数可实现跨平台灵活性。默认情况下，`mwIndex` 等同于 C 中的 `size_t`。

包含此类型的 C 头文件是：

```c
#include "matrix.h"
```

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mex` | `mwSize` | `mwSignedIndex`

#### 主题

- "在 C MEX 文件中创建二维元胞数组"
- "在 C MEX 文件中处理大型 mxArray"

### mwIndex（Fortran）

用于 mxArray 索引值的 Fortran 类型

#### 描述

`mwIndex` 是一种表示索引值（例如数组索引）的类型。使用此函数可实现跨平台灵活性。默认情况下，`mwIndex` 等同于 `INTEGER*4` 或 `INTEGER*8`，具体取决于平台和编译标志。

在 Fortran 中，`mwIndex` 是一个预处理器宏。包含此类型的 Fortran 头文件是：

```fortran
#include "fintrf.h"
```

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mex` | `mwSize` | `mwSignedIndex`

#### 主题

"处理大型 mxArray"

### mwPointer（Fortran）

Fortran 指针类型

#### 描述

`mwPointer` 预处理器宏声明了适当的 Fortran 类型，该类型表示指向 `mxArray` 的指针，`mxArray` 是 MATLAB 数据的基础类型。包含此宏的 Fortran 头文件是：

```fortran
#include "fintrf.h"
```

Fortran 预处理器会将 `mwPointer` 转换为适合您编译文件的平台的 Fortran 声明。在 64 位平台上，表示指针的 Fortran 类型是 `INTEGER*8`。在 32 位平台上，该类型是 `INTEGER*4`。如果您的 Fortran 编译器支持预处理，您可以使用 `mwPointer` 来声明表示指针的函数、参数和变量。如果您不能使用 `mwPointer`，请确保您的声明具有适合您编译 Fortran 代码的平台的正确大小。

#### 示例

此示例在 Fortran MEX 文件中声明 `mexFunction` 的参数。

```fortran
subroutine mexFunction(nlhs, plhs, nrhs, prhs)
mwPointer plhs(*), prhs(*)
integer nlhs, nrhs
```

有关更多示例，请参阅 `matlabroot/extern/examples` 文件夹中名称以 `.F` 结尾的 Fortran 文件。

#### 版本历史

**在 R2006a 中引入**

#### 另请参阅

`mexFunction`

#### 主题

"数据类型"
"MATLAB 数据"

### mwSignedIndex（C）

用于 mxArray 大小值的有符号整数 C 类型

#### 描述

`mwSignedIndex` 是一种有符号整数类型，表示大小值（例如数组维度）。使用此函数可实现跨平台灵活性。默认情况下，`mwSignedIndex` 等同于 C++ 中的 `ptrdiff_t`。

包含此类型的 C 头文件是：

```c
#include "matrix.h"
```

#### 版本历史

在 R2009a 中引入

#### 另请参阅

`mwSize` | `mwIndex`

### mwSignedIndex（Fortran）

用于 mxArray 大小值的有符号整数 Fortran 类型

#### 描述

`mwSignedIndex` 是一种有符号整数类型，表示大小值（例如数组维度）。使用此函数可实现跨平台灵活性。默认情况下，`mwSignedIndex` 等同于 `INTEGER*4` 或 `INTEGER*8`，具体取决于平台和编译标志。

包含此类型的 Fortran 头文件是：

```fortran
#include "fintrf.h"
```

#### 版本历史

在 R2009a 中引入

#### 另请参阅

`mwSize` | `mwIndex`

### mwSize（C）

用于 mxArray 大小值的 C 类型

#### 描述

`mwSize` 是一种表示大小值（例如数组维度）的类型。使用此函数可实现跨平台灵活性。默认情况下，`mwSize` 等同于 `size_t`。`mwSize` 是一种无符号类型，即非负整数。

使用 `mex -compatibleArrayDims` 开关时，`mwSize` 等同于 `int`。

包含此类型的 C 头文件是：

```c
#include "matrix.h"
```

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mex` | `mwIndex` | `mwSignedIndex`

### mwSize（Fortran）

用于 mxArray 大小值的 Fortran 类型

#### 描述

`mwSize` 是一种表示大小值（例如数组维度）的类型。使用此函数可实现跨平台灵活性。`mwSize` 是一种无符号类型，即非负整数。

使用 `mex -compatibleArrayDims` 开关时，`mwSize` 等同于 `INTEGER*4` 或 `INTEGER*8`，具体取决于平台和编译标志。

在 Fortran 中，`mwSize` 是一个预处理器宏。包含此类型的 Fortran 头文件是：

```fortran
#include "fintrf.h"
```

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mex` | `mwIndex` | `mwSignedIndex`

### mxAddField（C 和 Fortran）

向结构体数组添加字段

#### C 语法

```c
#include "matrix.h"
extern int mxAddField(mxArray *pm, const char *fieldname);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxAddField(pm, fieldname)
mwPointer pm
character*(*) fieldname
```

#### 参数

`pm`
    指向结构体 mxArray 的指针
`fieldname`
    要添加的字段的名称

#### 返回值

成功时返回字段编号，如果输入无效或发生内存不足情况，则返回 -1。

#### 描述

调用 `mxAddField` 向结构体数组添加字段。使用 `mxCreate*` 函数创建值，并使用 `mxSetFieldByNumber` 设置字段的各个值。

#### 另请参阅

`mxRemoveField`、`mxSetFieldByNumber`

#### 版本历史

在 R2006a 之前引入

### mxArray（C）

MATLAB 数组的 C 类型

#### 描述

MATLAB 数据的基础类型。`mxArray` 是一种 C 语言不透明类型。包含此类型的头文件是：

```c
#include "matrix.h"
```

有关 `mxArray` 如何与 MATLAB 支持的变量配合工作的信息，请参阅 "MATLAB 数据"。

所有 C MEX 文件都以一个称为 `mexFunction` 的网关例程开始，该例程要求输入和输出参数都是 `mxArray`。有关 C MEX 文件网关例程的信息，请参阅 "C MEX 文件的组成部分"。

一旦在 MEX 文件中获得了 MATLAB 数据，请使用 C Matrix API 中的函数来操作数据，并使用 C MEX API 中的函数在 MATLAB 环境中执行操作。使用 `mxArray` 在这些函数之间传递数据。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatecharmatrixfromstr.c`

#### 限制

- 在 Simulink S 函数中，不要将 `plhs` `mxArray` 指针存储在 MEX 函数完成后仍然存在的任何 S 函数块状态中。输出 `mxArray` 具有临时作用域，并在 MEX 函数调用结束时自动销毁。

#### 提示

- 有关 MATLAB 语言脚本和函数中的数据信息，请参阅 "数据类型"。
- 有关在其他 MathWorks 产品中对 `mxArray` 错误进行故障排除的信息，请搜索该产品的文档。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mexFunction` | `mxClassID` | `mxCreateDoubleMatrix` | `mxCreateNumericArray` | `mxCreateString` | `mxDestroyArray` | `matlab::data::Array`

#### 主题

"C MEX 文件的组成部分"

## 1 API 参考

"数据类型"
"MATLAB 数据"

### mxArrayToString（C）

数组转字符串

#### C 语法

```c
#include "matrix.h"
char *mxArrayToString(const mxArray *array_ptr);
```

#### 描述

调用 `mxArrayToString` 将 `mxCHAR` 数组的字符数据复制到 C 风格字符串中。C 风格字符串始终以 NULL 字符结尾，并按列优先顺序存储。如果数组包含多行，则按列将行复制到单个数组中。

此函数类似于 `mxGetString`，但有以下不同之处：

- `mxArrayToString` 不需要字符串长度作为输入。
- 从 R2022a 开始，`mxArrayToString` 返回 UTF-8 编码的字符串。

#### 输入参数

**array_ptr — 指向 mxCHAR 数组的指针**
`const mxArray *`

指向 mxCHAR 数组的指针，指定为 `const mxArray *`。

#### 输出参数

**str — C 风格字符串**
`char * | NULL`

本地代码页（LCP）编码的 C 风格字符串，指定为 `char *`。要将数组转换为 UTF-8 编码的字符串，请使用 `mxArrayToUTF8String`。

失败时返回 NULL。失败的可能原因包括内存不足和指定的数组不是 `mxCHAR` 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- `mexatexit.c`

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatecharmatrixfromstr.c`

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateString | mxGetString | mxArrayToUTF8String | mxCreateCharArray | mxCreateCharMatrixFromStrings

### mxArrayToUTF8String (C)

将数组转换为 UTF-8 编码的字符串

#### C 语法

```c
#include "matrix.h"
char *mxArrayToUTF8String(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针。

#### 返回值

UTF-8 编码的 C 风格字符串。失败时返回 NULL。失败的可能原因包括内存不足和指定的数组不是 mxArray。

#### 说明

调用 `mxArrayToUTF8String` 将 mxArray 的字符数据复制到 C 风格字符串中。数据按列优先顺序存储。如果数组包含多行，则按列将行复制到单个数组中。

#### 另请参阅

mxArrayToString, mxFree, mxCreateCharArray, mxCreateString, mxGetString

#### 版本历史

在 R2015a 中引入

R2020b：添加了 UTF-8 支持

`mxArrayToUTF8String` 函数返回 UTF-8 编码的数据。

### mxAssert (C)

用于调试目的检查断言值

#### C 语法

```c
#include "matrix.h"
void mxAssert(int expr, char *error_message);
```

#### 参数

expr
    断言的值
error_message
    断言失败原因的描述

#### 说明

与 ANSI C 的 `assert` 宏类似，`mxAssert` 检查断言的值，仅当断言成立时才继续执行。如果 `expr` 计算结果为逻辑 1（真），`mxAssert` 不执行任何操作。如果 `expr` 计算结果为逻辑 0（假），`mxAssert` 将终止 MEX 文件并向 MATLAB 命令窗口打印错误。错误包含失败断言的表达式、失败断言发生的文件名和行号，以及 `error_message` 文本。`error_message` 允许您指定对断言失败原因的更好描述。如果您不希望在失败断言消息后跟随描述，请使用空字符串。

`mex` 脚本在构建优化的 MEX 函数时会关闭这些断言，因此仅将断言用于调试目的。要使用 `mxAssert`，请使用 `mex -g filename` 语法构建 MEX 文件。

断言是维护内部逻辑一致性的一种方式。使用它们来防止您误用自己的代码，并在逻辑错误被捕获之前阻止其传播。不要使用断言来防止代码用户误用它。

断言可以被 C 预处理器从代码中移除。您可以在开发期间使用这些检查，然后在代码正常工作时将其移除。在开发期间使用断言进行故障排除，而不会减慢最终产品的速度。

#### 另请参阅

mxAssertS, mexErrMsgIdAndTxt

#### 版本历史

在 R2006a 之前引入

### mxAssertS (C)

检查断言值但不打印断言文本

#### C 语法

```c
#include "matrix.h"
void mxAssertS(int expr, char *error_message);
```

#### 参数

expr
    断言的值
error_message
    断言失败原因的描述

#### 说明

`mxAssertS` 类似于 `mxAssert`，但 `mxAssertS` 不打印失败断言的文本。

#### 另请参阅

mxAssert

#### 版本历史

在 R2006a 之前引入

### mxCalcSingleSubscript (C)

从第一个元素到所需元素的偏移量

#### C 语法

```c
#include "matrix.h"
mwIndex mxCalcSingleSubscript(const mxArray *pm, mwSize nsubs, mwIndex *subs);
```

#### 说明

调用 `mxCalcSingleSubscript` 来确定 `mxArray` 的开头与该 `mxArray` 的给定元素之间有多少个元素。该函数将下标转换为线性索引。

例如，给定一个像 (5,7) 这样的下标，`mxCalcSingleSubscript` 返回从数组的第一个元素到 (5,7) 元素的距离。请记住，无论 MATLAB `mxArray` 看起来有多少维，`mxArray` 数据类型在内部都以一维数组表示所有数据元素。有关内部表示的示例，请参阅“数据存储”。

避免使用 `mxCalcSingleSubscript` 来遍历数组的元素。在 C 中，找到数组的起始地址然后使用指针自增来访问连续元素更有效率。例如，要找到数值数组的起始地址，请调用类型化数据访问函数之一，例如 `mxGetDoubles` 或 `mxGetComplexDoubles`。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 `mxArray` 数组的指针，指定为 `const mxArray*`。

**nsubs — 元素数量**
`mwSize`

`subs` 数组中的元素数量，指定为 `mwSize`。通常，您将 `nsubs` 设置为等于 `pm` 指向的 `mxArray` 中的维数。

**subs — 下标数组**
`mwIndex`

下标数组，指定为 `mwIndex`。数组中的每个值指定该维度的下标。`subs(1)` 中的值指定行下标，`subs(2)` 中的值指定列下标。使用基于 1 的索引作为下标。例如，要在 `subs` 中表示二维 `mxArray` 的起始元素，请将 `subs(1)` 设置为 1，将 `subs(2)` 设置为 1。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxcalcsinglesubscript.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetCell | mxSetCell

### mxCalcSingleSubscript (Fortran)

从第一个元素到所需元素的偏移量

#### Fortran 语法

```fortran
#include "fintrf.h"
mwIndex mxCalcSingleSubscript(pm, nsubs, subs)
mwPointer pm
mwSize nsubs
mwIndex subs
```

#### 说明

调用 `mxCalcSingleSubscript` 来确定 `mxArray` 的开头与该 `mxArray` 的给定元素之间有多少个元素。该函数将下标转换为线性索引。

例如，给定一个像 (5,7) 这样的下标，`mxCalcSingleSubscript` 返回从数组的第一个元素到 (5,7) 元素的距离。请记住，无论 MATLAB `mxArray` 看起来有多少维，`mxArray` 数据类型在内部都以一维数组表示所有数据元素。有关内部表示的示例，请参阅“数据存储”。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 `mxArray` 数组的指针，指定为 `mwPointer`。

**nsubs — 元素数量**
`mwSize`

`subs` 数组中的元素数量，指定为 `mwSize`。通常，您将 `nsubs` 设置为等于 `pm` 指向的 `mxArray` 中的维数。

**subs — 下标数组**
`mwIndex`

下标数组，指定为 `mwIndex`。数组中的每个值指定该维度的下标。`subs(1)` 中的值指定行下标，`subs(2)` 中的值指定列下标。使用基于 1 的索引作为下标。例如，要在 `subs` 中表示二维 `mxArray` 的起始元素，请将 `subs(1)` 设置为 1，将 `subs(2)` 设置为 1。

#### 返回值

`mxArray` 的开头与指定下标之间的元素数量或索引。该数字是下标的线性索引等效值。许多矩阵库例程（例如 `mxGetField`）需要索引作为参数。

如果 `subs` 描述的是 `mxArray` 的起始元素，`mxCalcSingleSubscript` 返回 0。如果 `subs` 描述的是 `mxArray` 的最后一个元素，`mxCalcSingleSubscript` 返回 N-1（其中 N 是元素总数）。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetCell | mxSetCell

### mxCalloc (C 和 Fortran)

使用 MATLAB 内存管理器为数组分配动态内存，初始化为 0

#### C 语法

```c
#include "matrix.h"
#include <stdlib.h>
void *mxCalloc(mwSize n, mwSize size);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxCalloc(n, size)
mwSize n, size
```

#### 参数

n
要分配的元素数量。这必须是一个非负数。
size
每个元素的字节数。（C 的 `sizeof` 运算符计算每个元素的字节数。）

#### 返回值

如果成功，返回指向分配的动态内存起始位置的指针。如果在 MAT 或引擎独立应用程序中不成功，`mxCalloc` 在 C 中返回 NULL（在 Fortran 中返回 0）。如果在 MEX 文件中不成功，MEX 文件将终止，控制权返回到 MATLAB 提示符。
当可用堆空间不足时，`mxCalloc` 不成功。

#### 说明

`mxCalloc` 分配足够的连续堆空间来容纳 n 个大小为 size 字节的元素，并将此新分配的内存初始化为 0。要在 MATLAB 应用程序中分配内存，请使用 `mxCalloc` 而不是 ANSI C 的 `calloc` 函数。
在 MEX 文件中（但不在 MAT 或引擎应用程序中），`mxCalloc` 将分配的内存注册到 MATLAB 内存管理器。当控制权返回到 MATLAB 提示符时，内存管理器会自动释放（或取消分配）此内存。
您如何管理此函数创建的内存取决于分配给它的数据的用途。如果您使用 `mxSetDoubles` 等函数将其分配给 `plhs[]` 中的输出参数，则 MATLAB 负责释放内存。
如果您在内部使用数据，则 MATLAB 内存管理器维护由该函数分配的所有内存的列表，并在控制权返回到 MATLAB 提示符时自动释放（取消分配）内存。通常，我们建议 MEX 文件函数销毁自己的临时数组并释放其自身动态分配的内存。在源 MEX 文件中执行此清理操作比依赖自动机制更高效。因此，当您使用完此函数分配的内存后，请调用 `mxFree` 来释放内存。

如果您未将此数据分配给输出参数，并且希望它在 MEX 文件完成后仍然存在，那么请在调用此函数后调用 `mexMakeMemoryPersistent`。如果您编写了一个具有持久内存的 MEX 文件，那么请务必注册一个 `mexAtExit` 函数，以便在您的 MEX 文件被清除时释放已分配的内存。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- arrayFillSetData.c
- phonebook.c
- revord.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c
- mxsetdimensions.c

#### 另请参阅

`mexAtExit`, `mexMakeArrayPersistent`, `mexMakeMemoryPersistent`, `mxDestroyArray`, `mxFree`, `mxMalloc`, `mxRealloc`

#### 版本历史记录

**在 R2006a 之前引入**

### mxChar (C)

字符串数组的类型

#### 描述

MATLAB 将 `mxArray` 字符串存储为 `mxChar` 类型，以表示 C 风格的 `char` 类型。MATLAB 使用 16 位无符号整数字符编码来表示 Unicode 字符。

包含此类型的头文件是：

```
#include "matrix.h"
```

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxmalloc.c`
- `mxcreatecharmatrixfromstr.c`

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- `explore.c`

#### 另请参阅

`mxCreateCharArray`

#### 提示

- 有关 MATLAB 语言脚本和函数中数据的信息，请参阅“数据类型”。

#### 版本历史记录

**在 R2006a 之前引入**

### mxClassID

标识数组类的枚举值

#### C 语法

```
typedef enum {
    mxUNKNOWN_CLASS,
    mxCELL_CLASS,
    mxSTRUCT_CLASS,
    mxLOGICAL_CLASS,
    mxCHAR_CLASS,
    mxVOID_CLASS,
    mxDOUBLE_CLASS,
    mxSINGLE_CLASS,
    mxINT8_CLASS,
    mxUINT8_CLASS,
    mxINT16_CLASS,
    mxUINT16_CLASS,
    mxINT32_CLASS,
    mxUINT32_CLASS,
    mxINT64_CLASS,
    mxUINT64_CLASS,
    mxFUNCTION_CLASS
} mxClassID;
```

#### 描述

各种 C Matrix API 函数需要或返回一个 mxClassID 参数。mxClassID 标识 mxArray 如何表示其数据元素。

#### 常量

##### mxUNKNOWN_CLASS

未确定的类。您不能为 mxArray 指定此类别。但是，如果 mxGetClassID 无法识别该类，它将返回此值。

##### mxCELL_CLASS

元胞 mxArray。

##### mxSTRUCT_CLASS

结构体 mxArray。

##### mxLOGICAL_CLASS

包含 mxLogical 数据的逻辑 mxArray。

##### mxCHAR_CLASS

包含 mxChar 数据的字符串 mxArray。

##### mxVOID_CLASS

保留。

##### mxDOUBLE_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | double |
| :--- | :--- |
| C 实数数据类型 | typedef double mxDouble; |
| C 复数数据类型 | typedef struct { mxDouble real, imag; } mxComplexDouble; |

##### mxSINGLE_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | single |
| :--- | :--- |
| C 实数数据类型 | typedef float mxSingle; |
| C 复数数据类型 | typedef struct { mxSingle real, imag; } mxComplexSingle; |

##### mxINT8_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | int8 |
| :--- | :--- |
| C 实数数据类型 | typedef int8_T mxInt8; |
| C 复数数据类型 | typedef struct { mxInt8 real, imag; } mxComplexInt8; |

##### mxUINT8_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | uint8 |
| :--- | :--- |
| C 实数数据类型 | typedef uint8_T mxUint8; |
| C 复数数据类型 | typedef struct { mxUint8 real, imag; } mxComplexUint8; |

##### mxINT16_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | int16 |
| :--- | :--- |
| C 实数数据类型 | typedef int16_T mxInt16; |
| C 复数数据类型 | typedef struct { mxInt16 real, imag; } mxComplexInt16; |

##### mxUINT16_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | uint16 |
| :--- | :--- |
| C 实数数据类型 | typedef uint16_T mxUint16; |
| C 复数数据类型 | typedef struct { mxUint16 real, imag; } mxComplexUint16; |

##### mxINT32_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | int32 |
| :--- | :--- |
| C 实数数据类型 | typedef int32_T mxInt32; |
| C 复数数据类型 | typedef struct { mxInt32 real, imag; } mxComplexInt32; |

##### mxUINT32_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | uint32 |
| :--- | :--- |
| C 实数数据类型 | typedef uint32_T mxUint32; |
| C 复数数据类型 | typedef struct { mxUint32 real, imag; } mxComplexUint32; |

##### mxINT64_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | int64 |
| :--- | :--- |
| C 实数数据类型 | typedef int64_T mxInt64; |
| C 复数数据类型 | typedef struct { mxInt64 real, imag; } mxComplexInt64; |

##### mxUINT64_CLASS

实数或复数数据类型的数值 mxArray。

| MATLAB 类型 | uint64 |
| :--- | :--- |
| C 实数数据类型 | typedef uint64_T mxUint64; |
| C 复数数据类型 | typedef struct { mxUint64 real, imag; } mxComplexUint64; |

##### mxFUNCTION_CLASS

标识函数句柄 mxArray。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 版本历史记录

**在 R2006a 之前引入**

#### 另请参阅

`mxGetClassID` | `mxCreateNumericArray` | `matlab::data::ArrayType`

### mxClassIDFromClassName (Fortran)

对应于类的标识符

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxClassIDFromClassName(classname)
character*(*) classname
```

#### 参数

classname
指定 MATLAB 类名的字符数组。有关有效 `classname` 选项的列表，请参阅 mxIsClass 参考页。

#### 返回值

MATLAB 软件内部用于表示 MATLAB 类 `classname` 的数字标识符。如果 `classname` 不是可识别的 MATLAB 类，则返回 unknown。

#### 描述

使用 `mxClassIDFromClassName` 获取任何 MATLAB 类的标识符。此函数最常用于为 `mxCreateNumericArray` 和 `mxCreateNumericMatrix` 提供 `classid` 参数。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- matsqint8.F

#### 版本历史记录

**在 R2006a 之前引入**

#### 另请参阅

`mxGetClassName` | `mxCreateNumericMatrix` | `mxCreateNumericArray` | `mxIsClass`

### mxComplexity (C)

指定数组是否具有虚部的标志

#### C 语法

```
typedef enum mxComplexity {mxREAL=0, mxCOMPLEX};
```

#### 常量

mxREAL
标识没有虚部的 mxArray。
mxCOMPLEX
标识具有虚部的 mxArray。

#### 描述

各种 Matrix Library 函数需要一个 mxComplexity 参数。您可以将 mxComplex 参数设置为 mxREAL 或 mxCOMPLEX。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c

#### 另请参阅

`mxCreateNumericArray`, `mxCreateDoubleMatrix`, `mxCreateSparse`

#### 版本历史记录

**在 R2006a 之前引入**

### mxCopyCharacterToPtr (Fortran)

将 CHARACTER 值从 Fortran 数组复制到指针数组

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxCopyCharacterToPtr(y, px, n)
character*(*) y
mwPointer px
mwSize n
```

#### 参数

y
字符 Fortran 数组

px
指向字符或名称数组的指针

n
要复制的元素数量

#### 描述

mxCopyCharacterToPtr 将 n 个字符值从 Fortran 字符数组 y 复制到由 px 指向的 MATLAB 字符向量中。此子程序对于在 MATLAB 指针数组和普通 Fortran 字符数组之间复制字符数据至关重要。

#### 版本历史记录

**在 R2006a 之前引入**

#### 另请参阅

`mxCopyPtrToCharacter` | `mxCreateCharArray` | `mxCreateString` | `mxCreateCharMatrixFromStrings`

### mxCopyComplex16ToPtr (Fortran)

将 COMPLEX*16 值从 Fortran 数组复制到指针数组

> **注意** `mxCopyComplex16ToPtr` 的函数签名在交错复数 API 中有所不同。

#### Fortran 语法

交错复数 API

```
#include "fintrf.h"
integer*4 mxCopyComplex16ToPtr(y, pd, n)
complex*16 y(n)
mwPointer pd
mwSize n
```

分离复数 API

```
#include "fintrf.h"
subroutine mxCopyComplex16ToPtr(y, pr, pi, n)
complex*16 y(n)
mwPointer pr, pi
mwSize n
```

#### 输入参数

- **y**: COMPLEX*16 Fortran 数组
- **pd**: 指向复数双精度 MATLAB 数组的指针
- **pr**: 指向双精度 MATLAB 数组实部数据的指针
- **pi**: 指向双精度 MATLAB 数组虚部数据的指针
- **n**: 要复制的元素数量

#### 输出参数

- **status**: 函数状态，当使用交错复数 API 时，以 `integer*4` 形式返回。

#### 描述

mxCopyComplex16ToPtr 将 n 个 COMPLEX*16 值从 Fortran COMPLEX*16 数组 y 复制到由以下指针指向的 MATLAB 数组中：

### mxCopyComplex8ToPtr (Fortran)

将 COMPLEX*8 值从 Fortran 数组复制到指针数组

> **注意** `mxCopyComplex8ToPtr` 的函数签名在交错复数 API 中有所不同。

#### Fortran 语法

交错复数 API

```
#include "fintrf.h"
integer*4 mxCopyComplex8ToPtr(y, pd, n)
complex*8 y(n)
mwPointer pd
mwSize n
```

分离复数 API

```
#include "fintrf.h"
subroutine mxCopyComplex8ToPtr(y, pr, pi, n)
complex*8 y(n)
mwPointer pr, pi
mwSize n
```

#### 输入参数

- **y**：COMPLEX*8 Fortran 数组
- **pd**：指向复数双精度 MATLAB 数组的指针
- **pr**：指向单精度 MATLAB 数组实部数据的指针
- **pi**：指向单精度 MATLAB 数组虚部数据的指针
- **n**：要复制的元素数量

#### 输出参数

- **status**：函数状态，当使用交错复数 API 时，以 `integer*4` 形式返回。

#### 说明

mxCopyComplex8ToPtr 将 n 个 COMPLEX*8 值从 Fortran COMPLEX*8 数组 y 复制到由以下指针指向的 MATLAB 数组中：

- 当使用交错复数 API（使用 -R2018a 选项构建）时，指向 pd。
- 当使用分离复数 API（使用 -R2017b 选项构建）时，指向 pr 和 pi。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyPtrToComplex8 | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCopyInteger1ToPtr (Fortran)

将 INTEGER*1 值从 Fortran 数组复制到指针数组

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxCopyInteger1ToPtr(y, px, n)
integer*1 y(n)
mwPointer px
mwSize n
```

#### 参数

y
    INTEGER*1 Fortran 数组

px
    指向数组实部或虚部数据的指针

n
    要复制的元素数量

#### 说明

mxCopyInteger1ToPtr 将 n 个 INTEGER*1 值从 Fortran INTEGER*1 数组 y 复制到由 px 指向的 MATLAB 数组（实部或虚部数组）中。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- matsqint8.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxCopyPtrToInteger1 | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyInteger2ToPtr (Fortran)

将 INTEGER*2 值从 Fortran 数组复制到指针数组

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxCopyInteger2ToPtr(y, px, n)
integer*2 y(n)
mwPointer px
mwSize n
```

#### 参数

y
    INTEGER*2 Fortran 数组

px
    指向数组实部或虚部数据的指针

n
    要复制的元素数量

#### 说明

mxCopyInteger2ToPtr 将 n 个 INTEGER*2 值从 Fortran INTEGER*2 数组 y 复制到由 px 指向的 MATLAB 数组（实部或虚部数组）中。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyPtrToInteger2 | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyInteger4Ptr (Fortran)

将 INTEGER*4 值从 Fortran 数组复制到指针数组

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxCopyInteger4Ptr(y, px, n)
integer*4 y(n)
mwPointer px
mwSize n
```

#### 参数

y
    INTEGER*4 Fortran 数组

px
    指向数组实部或虚部数据的指针

n
    要复制的元素数量

#### 说明

mxCopyInteger4Ptr 将 n 个 INTEGER*4 值从 Fortran INTEGER*4 数组 y 复制到由 px 指向的 MATLAB 数组（实部或虚部数组）中。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyPtrToInteger4 | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToCharacter (Fortran)

将 CHARACTER 值从指针数组复制到 Fortran 数组

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxCopyPtrToCharacter(px, y, n)
mwPointer px
character*(*) y
mwSize n
```

#### 参数

px
    指向字符或名称数组的指针
y
    字符 Fortran 数组
n
    要复制的元素数量

#### 说明

mxCopyPtrToCharacter 将 n 个字符值从由 px 指向的 MATLAB 数组复制到 Fortran 字符数组 y 中。此子程序对于将字符数据从 MATLAB 指针数组复制到普通 Fortran 字符数组至关重要。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matdemo2.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyCharacterToPtr | mxCreateCharArray | mxCreateString | mxCreateCharMatrixFromStrings

### mxCopyPtrToComplex16 (Fortran)

将 COMPLEX*16 值从指针数组复制到 Fortran 数组

> **注意** mxCopyPtrToComplex16 的函数签名在交错复数 API 中有所不同。

#### Fortran 语法

交错复数 API

```
#include "fintrf.h"
integer*4 mxCopyPtrToComplex16(pd, y, n)
mwPointer pd
complex*16 y(n)
mwSize n
```

分离复数 API

```
#include "fintrf.h"
subroutine mxCopyPtrToComplex16(pr, pi, y, n)
mwPointer pr, pi
complex*16 y(n)
mwSize n
```

#### 输入参数

- **pd**：指向复数双精度 MATLAB 数组的指针
- **pr**：指向双精度 MATLAB 数组实部数据的指针
- **pi**：指向双精度 MATLAB 数组虚部数据的指针
- **y**：COMPLEX*16 Fortran 数组
- **n**：要复制的元素数量

#### 输出参数

- **status**：函数状态，当使用交错复数 API 时，以 `integer*4` 形式返回。

#### 说明

mxCopyPtrToComplex16 将 n 个 COMPLEX*16 值从指定的 MATLAB 数组复制到 Fortran COMPLEX*16 数组 y 中。MATLAB 数组由以下指针指向：

- 当使用交错复数 API（使用 -R2018a 选项构建）时，指向 pd。
- 当使用分离复数 API（使用 -R2017b 选项构建）时，指向 pr 和 pi。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- convec.F
- complexAdd.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyComplex16ToPtr | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToComplex8 (Fortran)

将 COMPLEX*8 值从指针数组复制到 Fortran 数组

> **注意** mxCopyPtrToComplex8 的函数签名在交错复数 API 中有所不同。

#### Fortran 语法

交错复数 API

```
#include "fintrf.h"
integer*4 mxCopyPtrToComplex8(pd, y, n)
mwPointer pd
complex*8 y(n)
mwSize n
```

分离复数 API

```
#include "fintrf.h"
subroutine mxCopyPtrToComplex8(pr, pi, y, n)
mwPointer pr, pi
complex*8 y(n)
mwSize n
```

#### 输入参数

- **pd**：指向复数双精度 MATLAB 数组的指针
- **pr**：指向单精度 MATLAB 数组实部数据的指针
- **pi**：指向单精度 MATLAB 数组虚部数据的指针
- **y**：COMPLEX*8 Fortran 数组
- **n**：要复制的元素数量

#### 输出参数

- **status**：函数状态，当使用交错复数 API 时，以 `integer*4` 形式返回。

#### 说明

mxCopyPtrToComplex8 将 n 个 COMPLEX*8 值从指定的 MATLAB 数组复制到 Fortran COMPLEX*8 数组 y 中。MATLAB 数组由以下指针指向：

- 当使用交错复数 API（使用 -R2018a 选项构建）时，指向 pd。
- 当使用分离复数 API（使用 -R2017b 选项构建）时，指向 pr 和 pi。

设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。当 Fortran 编译器不支持 %VAL 构造时，请使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- convec.F
- complexAdd.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCopyPtrToComplex16 | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToComplex8 (Fortran)

将指针数组中的复数单精度值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToComplex8(px, y, n)
mwPointer px
complex*8 y(n)
mwSize n
```

#### 参数

px
    指向数组实部或虚部数据的指针

y
    COMPLEX*8 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToComplex8 将 `n` 个 COMPLEX*8 值从 `px` 指向的 MATLAB 数组（实部或虚部数组）复制到 Fortran COMPLEX*8 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyComplex8ToPtr | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCopyPtrToInteger1 (Fortran)

将指针数组中的整数单字节值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToInteger1(px, y, n)
mwPointer px
integer*1 y(n)
mwSize n
```

#### 参数

px
    指向数组实部或虚部数据的指针

y
    INTEGER*1 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToInteger1 将 `n` 个 INTEGER*1 值从 `px` 指向的 MATLAB 数组（实部或虚部数组）复制到 Fortran INTEGER*1 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matsqint8.F

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyInteger1ToPtr | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToInteger2 (Fortran)

将指针数组中的整数双字节值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToInteger2(px, y, n)
mwPointer px
integer*2 y(n)
mwSize n
```

#### 参数

px
    指向数组实部或虚部数据的指针

y
    INTEGER*2 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToInteger2 将 `n` 个 INTEGER*2 值从 `px` 指向的 MATLAB 数组（实部或虚部数组）复制到 Fortran INTEGER*2 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyInteger2ToPtr | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToInteger4 (Fortran)

将指针数组中的整数四字节值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToInteger4(px, y, n)
mwPointer px
integer*4 y(n)
mwSize n
```

#### 参数

px
    指向数组实部或虚部数据的指针

y
    INTEGER*4 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToInteger4 将 `n` 个 INTEGER*4 值从 `px` 指向的 MATLAB 数组（实部或虚部数组）复制到 Fortran INTEGER*4 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyInteger4ToPtr | mxCreateNumericArray | mxCreateNumericMatrix

### mxCopyPtrToPtrArray (Fortran)

将指针数组中的指针值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToPtrArray(px, y, n)
mwPointer px
mwPointer y(n)
mwSize n
```

#### 参数

px
    指向指针数组的指针

y
    mwPointer 值的 Fortran 数组

n
    要复制的指针数量

#### 描述

mxCopyPtrToPtrArray 将 `n` 个指针从 `px` 指向的 MATLAB 数组复制到 Fortran 数组 `y` 中。此子程序对于将 `matGetDir` 的输出复制到指针数组至关重要。调用此函数后，`y` 的每个元素都包含一个指向字符串的指针。你可以通过将 `y` 的每个元素作为第一个参数传递给 `mxCopyPtrToCharacter`，将这些字符串转换为 Fortran 字符数组。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matdemo2.F

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

matGetDir | mxCopyPtrToCharacter

### mxCopyPtrToReal4 (Fortran)

将指针数组中的单精度实数值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToReal4(px, y, n)
mwPointer px
real*4 y(n)
mwSize n
```

#### 参数

px
    指向单精度 MATLAB 数组实部或虚部数据的指针

y
    REAL*4 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToReal4 将 `n` 个 REAL*4 值从 `px` 指向的 MATLAB 数组（pr 或 pi 数组）复制到 Fortran REAL*4 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyReal4ToPtr | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCopyPtrToReal8 (Fortran)

将指针数组中的双精度实数值复制到 Fortran 数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyPtrToReal8(px, y, n)
mwPointer px
real*8 y(n)
mwSize n
```

#### 参数

px
    指向双精度 MATLAB 数组实部或虚部数据的指针

y
    REAL*8 Fortran 数组

n
    要复制的元素数量

#### 描述

mxCopyPtrToReal8 将 `n` 个 REAL*8 值从 `px` 指向的 MATLAB 数组（pr 或 pi 数组）复制到 Fortran REAL*8 数组 `y` 中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- fengdemo.F

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- timestwo.F
- xtimesy.F

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyReal8ToPtr | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCopyReal4ToPtr (Fortran)

将 Fortran 数组中的单精度实数值复制到指针数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyReal4ToPtr(y, px, n)
real*4 y(n)
mwPointer px
mwSize n
```

#### 参数

y
    REAL*4 Fortran 数组

px
    指向单精度 MATLAB 数组实部或虚部数据的指针

n
    要复制的元素数量

#### 描述

mxCopyReal4ToPtr 将 `n` 个 REAL*4 值从 Fortran REAL*4 数组 `y` 复制到 `px` 指向的 MATLAB 数组（pr 或 pi 数组）中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyPtrToReal4 | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCopyReal8ToPtr (Fortran)

将 Fortran 数组中的双精度实数值复制到指针数组

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxCopyReal8ToPtr(y, px, n)
real*8 y(n)
mwPointer px
mwSize n
```

#### 参数

y
    REAL*8 Fortran 数组

px
    指向双精度 MATLAB 数组实部或虚部数据的指针

n
    要复制的元素数量

#### 描述

mxCopyReal8ToPtr 将 `n` 个 REAL*8 值从 Fortran REAL*8 数组 `y` 复制到 `px` 指向的 MATLAB 数组（pr 或 pi 数组）中。

此函数用于设置标准 Fortran 数组，以便作为参数传递给 MEX 文件的计算例程或从其接收参数。请在不支持 `%VAL` 构造的 Fortran 编译器中使用此子程序。

#### 示例

请参阅 *matlabroot*/extern/examples/eng_mat 中的以下示例：

- matdemo1.F
- fengdemo.F

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- timestwo.F
- xtimesy.F

#### 版本历史

在 R2006a 版本之前引入

#### 另请参阅

mxCopyPtrToReal8 | mxCreateNumericArray | mxCreateNumericMatrix | mxGetData | mxGetImagData

### mxCreateCellArray (C 和 Fortran)

N 维元胞数组

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateCellArray(mwSize ndim, const mwSize *dims);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxCreateCellArray(ndim, dims)
mwSize ndim
mwSize dims(ndim)
```

#### 参数

ndim
    创建的元胞数组的维度数。例如，要创建一个三维元胞 mxArray，请将 `ndim` 设置为 3。

dims
    维度数组。维度数组中的每个元素包含 mxArray 在该维度上的大小。例如，在 C 中，将 `dims[0]` 设置为 5，`dims[1]` 设置为 7，即可建立一个 5×7 的 mxArray。在 Fortran 中，将 `dims(1)` 设置为 5，`dims(2)` 设置为 7，即可建立一个 5×7 的 mxArray。通常，`dims` 数组包含 `ndim` 个元素。

#### 返回值

指向创建的 mxArray 的指针。如果在独立（非 MEX 文件）应用程序中失败，在 C 中返回 NULL（在 Fortran 中返回 0）。如果在 MEX 文件中失败，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 mxArray 时，函数将失败。

#### 描述

使用 `mxCreateCellArray` 创建一个由 `ndim` 和 `dims` 定义大小的元胞 mxArray。例如，在 C 中，要建立一个维度为 4×8×7 的三维元胞 mxArray，请设置：

```c
ndim = 3;
dims[0] = 4; dims[1] = 8; dims[2] = 7;
```

在 Fortran 中，要建立一个维度为 4×8×7 的三维元胞 mxArray，请设置：

```fortran
ndim = 3;
dims(1) = 4; dims(2) = 8; dims(3) = 7;
```

创建的元胞 mxArray 是未填充的；`mxCreateCellArray` 将每个元胞初始化为 NULL。要将数据放入元胞，请调用 `mxSetCell`。

## 1 API 参考

MATLAB 会自动移除 `dims` 参数中指定的任何尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 `[4 1 7 1 1]`，则结果数组的维度为 4-by-1-by-7。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- phonebook.c

#### 另请参阅

`mxCreateCellMatrix`、`mxGetCell`、`mxSetCell`、`mxIsCell`

#### 版本历史记录

**在 R2006a 之前引入**

### mxCreateCellMatrix（C 和 Fortran）

二维元胞数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateCellMatrix(mwSize m, mwSize n);
```

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateCellMatrix(m, n)
mwSize m, n
```

#### 参数

m
    行数

n
    列数

#### 返回值

指向已创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中未成功创建，则在 C 中返回 `NULL`（在 Fortran 中返回 0）。如果在 MEX 文件中未成功创建，则 MEX 文件终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

#### 说明

使用 `mxCreateCellMatrix` 创建一个 m-by-n 的二维元胞 `mxArray`。创建的元胞 `mxArray` 未填充数据；`mxCreateCellMatrix` 在 C 中将每个元胞初始化为 `NULL`（在 Fortran 中初始化为 0）。要将数据放入元胞中，请调用 `mxSetCell`。

`mxCreateCellMatrix` 与 `mxCreateCellArray` 相同，但 `mxCreateCellMatrix` 只能创建二维 `mxArray`，而 `mxCreateCellArray` 可以创建维度大于 1 的任意维度的 `mxArray`。

#### 示例

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxcreatecellmatrix.c
- mxcreatecellmatrixf.F

#### 另请参阅

mxCreateCellArray

#### 版本历史记录

在 R2006a 之前引入

### mxCreateCharArray（C）

N 维 mxChar 数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateCharArray(mwSize ndim, const mwSize *dims);
```

#### 说明

使用 `mxCreateCharArray` 创建一个 N 维 `mxChar` 数组，其中每个元素都设置为 `NULL`。

MATLAB 会自动移除 `dims` 参数中指定的任何尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 `[4 1 7 1 1]`，则结果数组的维度为 4-by-1-by-7。

#### 输入参数

**ndim — 维度数**
`mwSize`

维度数，指定为 `mwSize`。如果指定为 0、1 或 2，则 `mxCreateCharArray` 将创建一个二维 `mxArray`。

**dims — 维度数组**
`const mwSize *`

维度数组，指定为 `const mwSize *`。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims[0]` 设置为 5，将 `dims[1]` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

#### 输出参数

**pm — 指向 mxArray 的指针**
`mxArray * | NULL`

指向类型为 `mxChar` 的 `mxArray` 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 版本历史记录

**在 R2006a 之前引入**

## 1 API 参考

#### 另请参阅

mxCreateCharMatrixFromStrings | mxCreateString

### mxCreateCharArray（Fortran）

N 维 mxChar 数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateCharArray(ndim, dims)
mwSize ndim
mwSize dims(ndim)
```

#### 说明

使用 `mxCreateCharArray` 创建一个 N 维 `mxChar` 数组，其中每个元素都设置为 0。

MATLAB 会自动移除 `dims` 参数中指定的任何尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 `[4 1 7 1 1]`，则结果数组的维度为 4-by-1-by-7。

#### 输入参数

**ndim — 维度数**
`mwSize`

维度数，指定为 `mwSize`。如果指定为 0、1 或 2，则 `mxCreateCharArray` 将创建一个二维 `mxArray`。

**dims — 维度数组**
`mwSize` 数组

维度数组，指定为 `mwSize` 数组。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims(1)` 设置为 5，将 `dims(2)` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

#### 输出参数

**pm — 指向 mxArray 的指针**
`mwPointer | 0`

指向类型为 `mxChar` 的 `mxArray` 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

mxCreateCharMatrixFromStrings | mxCreateString

### mxCreateCharMatrixFromStrings（C）

初始化为指定值的二维 mxChar 数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateCharMatrixFromStrings(mwSize m, const char **str);
```

#### 说明

使用 `mxCreateCharMatrixFromStrings` 创建一个二维 `mxArray`，其中每一行都初始化为 `str` 中的一个字符串。`mxArray` 的维度为 m-by-max，其中 max 是 `str` 中最长字符串的长度。

`mxArray` 将其数据元素表示为 `mxChar` 而不是 C `char`。

#### 输入参数

**m — 字符串数量**
`mwSize`

字符串数量，指定为 `mwSize`。

**str — 字符串数组**
`const char **`

字符串数组，指定为 `const char **`。该数组必须包含至少 `m` 个字符串。

#### 输出参数

**pm — 指向 mxArray 的指针**
`mxArray * | NULL`

指向类型为 `mxChar` 的 `mxArray` 的指针，指定为 `mxArray *`。

当 `str` 包含的字符串少于 `m` 个或没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的以下示例：

- mxcreatecharmatrixfromstr.c

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

mxCreateCharArray | mxCreateString | mxGetString

### mxCreateCharMatrixFromStrings（Fortran）

初始化为指定值的二维 mxChar 数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateCharMatrixFromStrings(m, str)
mwSize m
character*(*) str(m)
```

#### 说明

使用 `mxCreateCharMatrixFromStrings` 创建一个二维 `mxArray`，其中每一行都初始化为 `str` 中的一个字符串。`mxArray` 的维度为 m-by-n，其中 n 是 `str(i)` 中的字符数。

#### 输入参数

**m — 字符串数量**
`mwSize`

字符串数量，指定为 `mwSize`。

**str — 字符串数组**
`character*(*)`

字符串数组，指定为大小为 `m` 的 `character*n` 数组，其中数组的每个元素为 `n` 字节。

#### 输出参数

**pm — 指向 mxArray 的指针**
`mwPointer | 0`

指向类型为 `mxChar` 的 `mxArray` 的指针，指定为 `mwPointer`。

当 `str` 包含的字符串少于 `m` 个或没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

mxCreateCharArray | mxCreateString | mxGetString

### mxCreateDoubleMatrix（C）

二维、双精度、浮点数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateDoubleMatrix(mwSize m, mwSize n, mxComplexity ComplexFlag);
```

#### 说明

使用 `mxCreateDoubleMatrix` 创建一个 m-by-n 的 `mxArray`。

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 函数会释放 `mxArray` 及其关联的实部和虚部元素。

#### 输入参数

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

**n — 列数**
`mwSize`

列数，指定为 `mwSize`。

**ComplexFlag — 复数数组指示符**
`mxComplexity`

复数数组指示符，指定为 `mxComplexity` 值。

对于使用 `mex -R2018a` 命令构建的应用程序，函数将每个数据元素初始化为 0。

对于所有其他 mex 版本特定的构建选项，函数将设置 `pr` 数组中的每个元素。如果 `ComplexFlag` 为 `mxCOMPLEX`，则函数将 `pi` 数组设置为 0。

#### 输出参数

**pm — 指向 mxArray 的指针**
`mxArray * | NULL`

指向类型为 `mxDouble` 的 `mxArray` 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- convec.c
- findnz.c
- matrixDivide.c
- sincall.c
- timestwo.c
- xtimesy.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateNumericArray | mxDestroyArray

### mxCreateDoubleMatrix (Fortran)

二维、双精度、浮点数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateDoubleMatrix(m, n, ComplexFlag)
mwSize m, n
integer*4 ComplexFlag
```

#### 说明

使用 mxCreateDoubleMatrix 创建一个 m×n 的 mxArray。

使用完毕后，请调用 mxDestroyArray。mxDestroyArray 会释放 mxArray 及其关联的实部和虚部元素。

#### 输入参数

**m — 行数**
mwSize

行数，指定为 mwSize。

**n — 列数**
mwSize

列数，指定为 mwSize。

**ComplexFlag — 复数数组指示符**
0 | 1

复数数组指示符，指定为 0 或 1。

对于使用 mex -R2018a 命令构建的应用程序，该函数将每个数据元素初始化为 0。

对于所有其他 mex 特定版本的构建选项，该函数会设置 pr 数组中的每个元素。如果 ComplexFlag 为 1，则该函数会将 pi 数组设置为 0。

#### 输出参数

**pm — mxArray 指针**
mwPointer | 0

如果成功，则返回指向类型为 mxDouble 的 mxArray 的指针，指定为 mwPointer。

当没有足够的空闲堆空间来创建 mxArray 时，该函数执行失败。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- convec.F
- dblmat.F
- matsq.F
- timestwo.F
- xtimesy.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateNumericArray | mxCreateNumericMatrix | mxDestroyArray

### mxCreateDoubleScalar (C)

初始化为指定值的标量、双精度数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateDoubleScalar(double value);
```

#### 说明

调用 `mxCreateDoubleScalar` 以创建一个类型为 `mxDouble` 的标量 `mxArray`。

在以下情况下，您可以使用 `mxCreateDoubleScalar` 代替 `mxCreateDoubleMatrix`。

| 替换为： | 使用： |
| --- | --- |
| `pa = mxCreateDoubleMatrix(1, 1, mxREAL);`<br>`*mxGetDoubles(pa) = value;` | `pa = mxCreateDoubleScalar(value);` |

使用完毕后，请调用 `mxDestroyArray`。

#### 输入参数

**value** — 标量值
`double`

标量值，指定为 `double`。

#### 输出参数

**pm** — mxArray 指针
`mxArray * | NULL`

如果成功，则返回指向类型为 `mxDouble` 的 `mxArray` 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行失败。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxCreateDoubleMatrix` | `mxDestroyArray`

### mxCreateDoubleScalar (Fortran)

初始化为指定值的标量、双精度数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateDoubleScalar(value)
real*8 value
```

#### 说明

调用 mxCreateDoubleScalar 以创建一个类型为 mxDouble 的标量 mxArray。

使用完毕后，请调用 mxDestroyArray。

在以下情况下，您可以使用 mxCreateDoubleScalar 代替 mxCreateDoubleMatrix。

| 替换为： | 使用： |
| --- | --- |
| pm = mxCreateDoubleMatrix(1, 1, 0)<br>mxCopyReal8ToPtr(value, mxGetDoubles(pm), 1) | pm = mxCreateDoubleScalar(value) |

#### 输入参数

**value — 标量值**
`real*8`

标量值，指定为 `real*8`。

#### 输出参数

**pm — mxArray 指针**
`mwPointer | 0`

如果成功，则返回指向 mxArray 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 mxArray 时，该函数执行失败。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateDoubleMatrix | mxDestroyArray

### mxCreateLogicalArray (C)

N 维逻辑数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateLogicalArray(mwSize ndim, const mwSize *dims);
```

#### 参数

ndim
维度数。如果您为 ndim 指定的值小于 2，mxCreateLogicalArray 会自动将维度数设置为 2。

dims
维度数组。维度数组中的每个元素包含该维度的数组大小。例如，将 dims[0] 设置为 5，将 dims[1] 设置为 7，将建立一个 5×7 的 mxArray。dims 数组中有 ndim 个元素。

#### 返回值

指向创建的 mxArray 的指针。如果在独立（非 MEX 文件）应用程序中执行失败，则返回 NULL。如果在 MEX 文件中执行失败，则 MEX 文件终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 mxArray 时，该函数执行失败。

#### 说明

调用 mxCreateLogicalArray 以创建一个由 mxLogical 元素组成的 N 维 mxArray。创建 mxArray 后，mxCreateLogicalArray 会将其所有元素初始化为逻辑 0。mxCreateLogicalArray 与 mxCreateLogicalMatrix 的不同之处在于，后者只能创建二维数组。

mxCreateLogicalArray 分配动态内存以存储创建的 mxArray。使用完毕后，请调用 mxDestroyArray 释放其内存。

MATLAB 会自动移除 dims 参数中指定的任何尾随单例维度。例如，如果 ndim 等于 5 且 dims 等于 [4 1 7 1 1]，则生成的数组维度为 4×1×7。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateLogicalMatrix | mxCreateSparseLogicalMatrix | mxCreateLogicalScalar

### mxCreateLogicalMatrix (C)

二维逻辑数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateLogicalMatrix(mwSize m, mwSize n);
```

#### 参数

m
    行数
n
    列数

#### 返回值

指向创建的 mxArray 的指针。如果在独立（非 MEX 文件）应用程序中执行失败，则返回 NULL。如果在 MEX 文件中执行失败，则 MEX 文件终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 mxArray 时，该函数执行失败。

#### 说明

使用 mxCreateLogicalMatrix 创建一个由 mxLogical 元素组成的 m×n mxArray。mxCreateLogicalMatrix 将数组中的每个元素初始化为逻辑 0。

使用完毕后，请调用 mxDestroyArray。mxDestroyArray 会释放 mxArray。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的以下示例：

- mxislogical.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateLogicalArray | mxCreateSparseLogicalMatrix | mxCreateLogicalScalar

### mxCreateLogicalScalar (C)

标量、逻辑数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateLogicalScalar(mxLogical value);
```

#### 参数

value
    您希望初始化数组的逻辑值

#### 返回值

指向创建的 mxArray 的指针。如果在独立（非 MEX 文件）应用程序中执行失败，则返回 NULL。如果在 MEX 文件中执行失败，则 MEX 文件终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 mxArray 时，该函数执行失败。

#### 说明

调用 mxCreateLogicalScalar 以创建一个标量逻辑 mxArray。mxCreateLogicalScalar 是一个便捷函数，可替代以下代码：

```
pa = mxCreateLogicalMatrix(1, 1);
*mxGetLogicals(pa) = value;
```

使用完毕后，请调用 mxDestroyArray 以销毁它。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateLogicalArray | mxCreateLogicalMatrix | mxIsLogicalScalar |
mxIsLogicalScalarTrue | mxGetLogicals | mxDestroyArray

### mxCreateNumericArray (C)

N维数值数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateNumericArray(mwSize ndim, const mwSize *dims,
    mxClassID classid, mxComplexity ComplexFlag);
```

#### 描述

使用 `mxCreateNumericArray` 创建一个 N 维 `mxArray`。数据元素具有由 `classid` 指定的数值数据类型。

`mxCreateNumericArray` 与 `mxCreateDoubleMatrix` 的区别如下：

- `mxCreateDoubleMatrix` 中的所有数据元素都是双精度浮点数。`mxCreateNumericArray` 中的数据元素可以是任何数值类型，包括不同的整数精度。
- `mxCreateDoubleMatrix` 仅创建二维数组。`mxCreateNumericArray` 可以创建二维或更多维度的数组。

MATLAB 会自动移除 `dims` 参数中指定的任何尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 [4 1 7 1 1]，则生成的数组维度为 4-by-1-by-7。

下表显示了与 MATLAB 类等效的 C `classid` 值。

| MATLAB 类名 | C classid 值 |
| :--- | :--- |
| int8 | mxINT8_CLASS |
| uint8 | mxUINT8_CLASS |
| int16 | mxINT16_CLASS |
| uint16 | mxUINT16_CLASS |
| int32 | mxINT32_CLASS |
| uint32 | mxUINT32_CLASS |
| int64 | mxINT64_CLASS |
| uint64 | mxUINT64_CLASS |
| single | mxSINGLE_CLASS |
| double | mxDOUBLE_CLASS |

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 函数会释放 `mxArray` 及其关联的实部和虚部元素。

#### 输入参数

**ndim — 维度数量**
`mwSize`

维度数量，指定为 `mwSize`。如果 `ndim` 小于 2，则 `mxCreateNumericArray` 将维度数量设置为 2。

**dims — 维度数组**
`const mwSize *`

维度数组，指定为 `const mwSize *`。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims[0]` 设置为 5，将 `dims[1]` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

**classid — 类标识符**
`mxClassID`

类标识符，指定为 `mxClassID` 枚举。`classid` 决定数值数据在内存中的表示方式。例如，`mxCreateNumericMatrix` 将 `mxINT16_CLASS` 值存储为 16 位有符号整数。

**ComplexFlag — 复数数组指示符**
`mxComplexity`

复数数组指示符，指定为 `mxComplexity` 值。

对于使用 `mex -R2018a` 命令构建的应用程序，该函数将每个数据元素初始化为 0。

对于所有其他 mex 特定版本的构建选项，该函数设置 `pr` 数组中的每个元素。如果 `ComplexFlag` 是 `mxCOMPLEX`，则该函数将 `pi` 数组设置为 0。

#### 输出参数

**pm — mxArray 指针**
`mxArray * | NULL`

指向类型为 `classid` 的 `mxArray` 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `phonebook.c`
- `doubleelement.c`
- `matrixDivide.c`
- `matsqint8.F`

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxisfinite.c`

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxClassID` | `mxComplexity` | `mxDestroyArray` | `mxCreateUninitNumericArray` | `mxCreateNumericMatrix`

### mxCreateNumericArray (Fortran)

N维数值数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateNumericArray(ndim, dims, classid, ComplexFlag)
mwSize ndim
mwSize dims(ndim)
integer*4 classid, ComplexFlag
```

#### 描述

使用 `mxCreateNumericArray` 创建一个 N 维 `mxArray`。

`mxCreateNumericArray` 与 `mxCreateDoubleMatrix` 的区别如下：

- `mxCreateDoubleMatrix` 中的所有数据元素都是双精度浮点数。`mxCreateNumericArray` 中的数据元素可以是任何数值类型，包括不同的整数精度。
- `mxCreateDoubleMatrix` 仅创建二维数组。`mxCreateNumericArray` 可以创建二维或更多维度的数组。

MATLAB 会自动移除 `dims` 参数中指定的任何尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 [4 1 7 1 1]，则生成的数组维度为 4-by-1-by-7。

下表显示了与 MATLAB 类等效的 Fortran 类型。

| MATLAB 类名 | Fortran 类型 |
| :--- | :--- |
| int8 | BYTE |
| int16 | INTEGER*2 |
| int32 | INTEGER*4 |
| int64 | INTEGER*8 |
| single | REAL*4<br>COMPLEX*8 |
| double | REAL*8<br>COMPLEX*16 |

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 函数会释放 `mxArray` 及其关联的实部和虚部元素。

#### 输入参数

**ndim — 维度数量**
`mwSize`

维度数量，指定为 `mwSize`。如果 `ndim` 小于 2，则 `mxCreateNumericArray` 将维度数量设置为 2。

**dims — 维度数组**
`mwSize` 数组

维度数组，指定为 `mwSize` 数组。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims(1)` 设置为 5，将 `dims(2)` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

**classid — 类标识符**
`integer*4`

类标识符，指定为 `integer*4`。`classid` 决定数值数据在内存中的表示方式。使用 `mxClassIdFromClassName` 函数从 MATLAB 类名派生 `classid` 值。

**ComplexFlag — 复数数组指示符**
`0 | 1`

复数数组指示符，指定为 0 或 1。

对于使用 `mex -R2018a` 命令构建的应用程序，该函数将每个数据元素初始化为 0。

对于所有其他 mex 特定版本的构建选项，该函数设置 `pr` 数组中的每个元素。如果 `ComplexFlag` 是 1，则该函数将 `pi` 数组设置为 0。

#### 输出参数

**pm — mxArray 指针**
`mwPointer | 0`

指向类型为 `classid` 的 mxArray 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 mxArray 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxClassIdFromClassName` | `mxDestroyArray` | `mxCreateNumericMatrix`

### mxCreateNumericMatrix (C)

2维数值矩阵

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateNumericMatrix(mwSize m, mwSize n, mxClassID classid, mxComplexity ComplexFlag);
```

#### 描述

使用 `mxCreateNumericMatrix` 创建一个 2 维 `mxArray`。`classid` 指定数组中元素的数值数据类型。

下表显示了与 MATLAB 类等效的 C `classid` 值。

| MATLAB 类名 | C classid 值 |
| :--- | :--- |
| int8 | mxINT8_CLASS |
| uint8 | mxUINT8_CLASS |
| int16 | mxINT16_CLASS |
| uint16 | mxUINT16_CLASS |
| int32 | mxINT32_CLASS |
| uint32 | mxUINT32_CLASS |
| int64 | mxINT64_CLASS |
| uint64 | mxUINT64_CLASS |
| single | mxSINGLE_CLASS |
| double | mxDOUBLE_CLASS |

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 函数会释放 `mxArray` 及其关联的实部和虚部元素。

#### 输入参数

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

**n — 列数**
`mwSize`

列数，指定为 `mwSize`。

**classid — 类标识符**
`mxClassID`

类标识符，指定为 `mxClassID` 枚举。`classid` 参数决定数值数据在内存中的表示方式。例如，`mxCreateNumericMatrix` 将 `mxINT16_CLASS` 值存储为 16 位有符号整数。

**ComplexFlag — 复数数组指示符**
`mxComplexity`

复数数组指示符，指定为 `mxComplexity` 值。

对于使用 `mex -R2018a` 命令构建的应用程序，该函数将每个数据元素初始化为 0。

对于所有其他 mex 特定版本的构建选项，该函数设置 `pr` 数组中的每个元素。如果 `ComplexFlag` 是 `mxCOMPLEX`，则该函数将 `pi` 数组设置为 0。

#### 输出参数

**pm — mxArray 指针**
`mxArray * | NULL`

指向类型为 `classid` 的 `mxArray` 的指针，指定为 `mxArray *`（如果成功）。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `arrayFillGetPr.c`

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxClassID` | `mxComplexity` | `mxDestroyArray` | `mxCreateUninitNumericMatrix` | `mxCreateNumericArray`

### mxCreateNumericMatrix (Fortran)

二维数值矩阵

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxCreateNumericMatrix(m, n, classid, ComplexFlag)
mwSize m, n
integer*4 classid, ComplexFlag
```

#### 描述

使用 `mxCreateNumericMatrix` 创建一个二维 `mxArray`。`classid` 指定了数组中元素的数值数据类型。

下表显示了与 MATLAB 类等效的 Fortran 类型。

| MATLAB 类名 | Fortran 类型 |
|---|---|
| int8 | BYTE |
| int16 | INTEGER*2 |
| int32 | INTEGER*4 |
| int64 | INTEGER*8 |
| single | REAL*4<br>COMPLEX*8 |
| double | REAL*8<br>COMPLEX*16 |

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 函数会释放 `mxArray` 及其关联的实部和虚部元素。

#### 输入参数

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

**n — 列数**
`mwSize`

列数，指定为 `mwSize`。

**classid — 类标识符**
`integer*4`

类标识符，指定为 `integer*4`。`classid` 参数决定了数值数据在内存中的表示方式。使用 `mxClassIdFromClassName` 函数可以从 MATLAB 类名派生出 `classid` 值。

**ComplexFlag — 复数数组指示符**
`0 | 1`

复数数组指示符，指定为 `0` 或 `1`。

对于使用 `mex -R2018a` 命令构建的应用程序，该函数将每个数据元素初始化为 `0`。

对于所有其他特定于 mex 版本的构建选项，该函数会设置 `pr` 数组中的每个元素。如果 `ComplexFlag` 为 `1`，则该函数会将 `pi` 数组设置为 `0`。

#### 输出参数

**pm — mxArray 指针**
`mwPointer | 0`

如果成功，则返回指向 `mxChar` 类型 `mxArray` 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `0`。

#### 示例

以下 Fortran 语句创建一个 4x3 的 `REAL*4` 元素矩阵，该矩阵没有虚部：

```fortran
C       Create 4x3 mxArray of REAL*4
        mxCreateNumericMatrix(4, 3,
     +              mxClassIDFromClassName('single'), 0)
```

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxClassIdFromClassName` | `mxDestroyArray` | `mxCreateNumericArray`

### mxCreateSparse (C 和 Fortran)

二维稀疏数组

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateSparse(mwSize m, mwSize n, mwSize nzmax,
                       mxComplexity ComplexFlag);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxCreateSparse(m, n, nzmax, ComplexFlag)
mwSize m, n, nzmax
integer*4 ComplexFlag
```

#### 参数

`m`
行数
`n`
列数
`nzmax`
`mxCreateSparse` 应分配的元素数量，用于容纳 `pr`、`ir` 数组，以及（如果 `ComplexFlag` 在 C 中为 `mxCOMPLEX`，在 Fortran 中为 `1`）`pi` 数组。将 `nzmax` 的值设置为大于或等于您计划放入 `mxArray` 的非零元素数量，但请确保 `nzmax` 小于或等于 `m*n`。`nzmax` 必须大于或等于 `1`。
`ComplexFlag`
如果您要创建的 `mxArray` 包含虚部数据，请在 C 中将 `ComplexFlag` 设置为 `mxCOMPLEX`（在 Fortran 中为 `1`）。否则，在 C 中将 `ComplexFlag` 设置为 `mxREAL`（在 Fortran 中为 `0`）。

#### 返回值

指向创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中不成功，在 C 中返回 `NULL`（在 Fortran 中返回 `0`）。如果在 MEX 文件中不成功，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行不成功。在这种情况下，请尝试减小 `nzmax`、`m` 或 `n`。

#### 描述

调用 `mxCreateSparse` 创建一个未填充的稀疏双精度 `mxArray`。返回的稀疏 `mxArray` 不包含任何稀疏信息，不能作为参数传递给任何 MATLAB 稀疏函数。要使返回的稀疏 `mxArray` 有用，请初始化 `pr`、`ir`、`jc` 以及（如果存在）`pi` 数组。

`mxCreateSparse` 为以下内容分配空间：

- 一个长度为 `nzmax` 的 `pr` 数组。
- 一个长度为 `nzmax` 的 `pi` 数组，但仅当 `ComplexFlag` 在 C 中为 `mxCOMPLEX`（在 Fortran 中为 `1`）时。
- 一个长度为 `nzmax` 的 `ir` 数组。
- 一个长度为 `n+1` 的 `jc` 数组。

使用完稀疏 `mxArray` 后，请调用 `mxDestroyArray` 以回收其所有堆空间。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `fulltosparse.c`
- `fulltosparse.F`

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxDestroyArray` | `mxSetNzmax` | `mxSetIr` | `mxSetJc` | `mxComplexity`

### mxCreateSparseLogicalMatrix (C)

二维、稀疏、逻辑数组

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateSparseLogicalMatrix(mwSize m, mwSize n,
    mwSize nzmax);
```

#### 参数

`m`
行数
`n`
列数
`nzmax`
`mxCreateSparseLogicalMatrix` 应分配的元素数量以容纳数据。将 `nzmax` 的值设置为大于或等于您计划放入 `mxArray` 的非零元素数量，但请确保 `nzmax` 小于或等于 `m*n`。`nzmax` 必须大于或等于 `1`。

#### 返回值

指向创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中不成功，返回 `NULL`。如果在 MEX 文件中不成功，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行不成功。

#### 描述

使用 `mxCreateSparseLogicalMatrix` 创建一个 `m` 行 `n` 列的 `mxLogical` 元素 `mxArray`。`mxCreateSparseLogicalMatrix` 将数组中的每个元素初始化为逻辑 `0`。

使用完 `mxArray` 后，请调用 `mxDestroyArray`。`mxDestroyArray` 会释放 `mxArray` 及其元素。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxCreateLogicalArray` | `mxCreateLogicalMatrix` | `mxCreateLogicalScalar` | `mxCreateSparse` | `mxIsLogical`

### mxCreateString (C)

初始化为指定字符串的一维数组

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateString(const char *str);
```

#### 描述

使用 `mxCreateString` 创建一个从 `str` 初始化的 `mxArray`。

使用完 `mxArray` 后，请调用 `mxDestroyArray`。

#### 输入参数

**str — 字符串**
`const char *`

字符串，指定为 `const char *`。此字符串可以使用 UTF-8 编码，或者为了向后兼容，使用本地代码页（LCP）编码。

#### 输出参数

**pm — mxArray 指针**
`mxArray * | NULL`

如果成功，则返回指向 `mxArray` 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `revord.c`

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatestructarray.c`
- `mxisclass.c`

#### 版本历史

**在 R2006a 之前引入**

**R2020b：添加了 UTF-8 支持**

`mxCreateString` 函数除了支持本地代码页（LCP）编码的字符串以向后兼容外，还接受 UTF-8 编码的数据。

#### 另请参阅

`mxCreateCharMatrixFromStrings` | `mxCreateCharArray`

### mxCreateString (Fortran)

初始化为指定字符串的一维数组

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxCreateString(str)
character*(*) str
```

#### 描述

使用 `mxCreateString` 创建一个初始化为 `str` 的 `mxArray`。许多 MATLAB 函数（如 `strcmp` 和 `upper`）需要字符串数组输入。

`mxCreateString` 支持多字节和单字节编码字符。在 Windows 和 Linux® 平台上，用户区域设置指定了默认编码。

使用完 `mxArray` 后，请调用 `mxDestroyArray`。

#### 输入参数

**str — 字符串**
`character*(*)`

字符串，指定为 `character*(*)`。仅支持 ASCII 字符。

#### 输出参数

**pm — mxArray 指针**
`mwPointer | 0`

如果成功，则返回指向 `mxChar` 类型 `mxArray` 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 `mxArray` 时，该函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `0`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `revord.F`

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- `matdemo1.F`

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateCharMatrixFromStrings | mxCreateCharArray

### mxCreateStructArray (C)

N 维结构体数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateStructArray(
    mwSize ndim, const mwSize *dims, int nfields, const char **fieldnames);
```

#### 说明

调用 `mxCreateStructArray` 以创建一个未填充的结构体 `mxArray`。结构体 `mxArray` 的每个元素包含相同数量的字段（由 `nfields` 指定）。每个字段都有一个名称，由 `fieldnames` 指定。MATLAB 结构体 `mxArray` 在概念上等同于 C 语言中的 `structs` 数组。

每个字段包含一个初始化为 `NULL` 的 `mxArray` 指针。调用 `mxSetField` 或 `mxSetFieldByNumber` 以在字段中放置一个非 `NULL` 的 `mxArray` 指针。

该函数会自动移除 `dims` 参数中指定的尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 `[4 1 7 1 1]`，则结果数组的维度为 4-by-1-by-7。

使用完 `mxArray` 后，调用 `mxDestroyArray` 以释放 `mxArray` 及其关联元素。

#### 输入参数

**ndim — 维度数量**
`mwSize`

维度数量，指定为 `mwSize`。如果 `ndim` 小于 2，则 `mxCreateStructArray` 将维度数量设置为 2。

**dims — 维度数组**
`array of const mwSize`

维度数组，指定为 `const mwSize` 数组。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims[0]` 设置为 5，将 `dims[1]` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

**nfields — 字段数量**
`int`

每个元素中的字段数量，指定为 `int`。

**fieldnames — 字段名称**
`const char **`

一个或多个字段名称，指定为 `const char **`。

字段名称必须是有效的 MATLAB 标识符，这意味着它们不能为 NULL 或空。字段名称区分大小写。要确定字段名称的最大长度，请使用 `namelengthmax` 函数。

#### 输出参数

**pm — mxArray 指针**
`mxArray * | NULL`

指向 mxArray 的指针，指定为 `mxArray *`。

当没有足够的空闲堆空间来创建 mxArray 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatestructarray.c`

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxDestroyArray` | `mxAddField` | `mxRemoveField` | `mxSetField` | `mxSetFieldByNumber` | `namelengthmax`

### mxCreateStructArray (Fortran)

N 维结构体数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateStructArray(ndim, dims, nfields, fieldnames)
mwSize ndim
mwSize dims(ndim)
integer*4 nfields
character*(*) fieldnames(nfields)
```

#### 说明

调用 `mxCreateStructArray` 以创建一个未填充的结构体 `mxArray`。结构体 `mxArray` 的每个元素包含相同数量的字段，由 `nfields` 指定。每个字段都有一个名称，由 `fieldnames` 指定。

每个字段包含一个初始化为 0 的 `mxArray` 指针。调用 `mxSetField` 或 `mxSetFieldByNumber` 以在字段中放置一个非 0 的 `mxArray` 指针。

该函数会自动移除 `dims` 参数中指定的尾随单例维度。例如，如果 `ndim` 等于 5 且 `dims` 等于 [4 1 7 1 1]，则结果数组的维度为 4-by-1-by-7。

使用完 `mxArray` 后，调用 `mxDestroyArray`。`mxDestroyArray` 函数释放 `mxArray` 及其关联元素。

#### 输入参数

**ndim — 维度数量**
`mwSize`

维度数量，指定为 `mwSize`。如果 `ndim` 小于 2，则 `mxCreateStructArray` 将维度数量设置为 2。

**dims — 维度数组**
`array of mwSize`

维度数组，指定为 `mwSize` 的 `ndim` 数组。

维度数组中的每个元素包含该维度的数组大小。例如，要创建一个 5-by-7 的数组，请将 `dims(1)` 设置为 5，将 `dims(2)` 设置为 7。

通常，`dims` 数组包含 `ndim` 个元素。

**nfields — 字段数量**
`integer*4`

每个元素中的字段数量，指定为 `integer*4`。

**fieldnames — 字段名称**
`character*(*)`

一个或多个字段名称，指定为 `character*(*)`。

字段名称必须是有效的 MATLAB 标识符，这意味着它们不能为空。字段名称区分大小写。要确定字段名称的最大长度，请使用 `namelengthmax` 函数。

#### 输出参数

**pm — mxArray 指针**
`mwPointer | 0`

指向 mxArray 的指针，指定为 `mwPointer`。

当没有足够的空闲堆空间来创建 mxArray 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxDestroyArray | mxAddField | mxRemoveField | mxSetField | mxSetFieldByNumber | namelengthmax | mxCreateStructMatrix

### mxCreateStructMatrix (C)

二维结构体数组

#### C 语法

```
#include "matrix.h"
mxArray *mxCreateStructMatrix(mwSize m, mwSize n, int nfields, const char **fieldnames);
```

#### 说明

调用 `mxCreateStructMatrix` 以创建一个未填充的二维结构体 `mxArray`。有关结构体的信息，请参阅 `mxCreateStructArray`。

使用完 `mxArray` 后，调用 `mxDestroyArray` 以释放 `mxArray` 及其关联元素。

#### 输入参数

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

**n — 列数**
`mwSize`

列数，指定为 `mwSize`。

**nfields — 字段数量**
`int`

每个元素中的字段数量，指定为 `int`。

**fieldnames — 字段名称**
`const char **`

一个或多个字段名称，指定为 `const char **`。

字段名称必须是有效的 MATLAB 标识符，这意味着它们不能为 NULL 或空。字段名称区分大小写。要确定字段名称的最大长度，请使用 `namelengthmax` 函数。

#### 输出参数

**pm — mxArray 指针**
`mxArray * | NULL`

指向 `mxArray` 的指针，指定为 `mxArray *`（如果成功）。

当没有足够的空闲堆空间来创建 `mxArray` 时，函数执行不成功。

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- phonebook.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCreateStructArray | namelengthmax

### mxCreateStructMatrix (Fortran)

二维结构体数组

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxCreateStructMatrix(m, n, nfields, fieldnames)
mwSize m, n
integer*4 nfields
character*(*) fieldnames(nfields)
```

#### 说明

调用 mxCreateStructMatrix 以创建一个未填充的二维结构体 mxArray。有关结构体的信息，请参阅 mxCreateStructArray。

使用完 mxArray 后，调用 mxDestroyArray。mxDestroyArray 释放 mxArray 及其关联元素。

#### 输入参数

**m — 行数**
mwSize

行数，指定为 mwSize。

**n — 列数**
mwSize

列数，指定为 mwSize。

**nfields — 字段数量**
integer*4

每个元素中的字段数量，指定为 integer*4。

**fieldnames — 字段名称**
character*(*)

一个或多个字段名称，指定为 character*(*)

字段名称必须是有效的 MATLAB 标识符，这意味着它们不能为空。字段名称区分大小写。要确定字段名称的最大长度，请使用 namelengthmax 函数。

**pm — mxArray 指针**
mwPointer | 0

指向 mxArray 的指针，指定为 mwPointer（如果成功）。

当没有足够的空闲堆空间来创建 mxArray 时，函数执行不成功。

### mxCreateUninitNumericArray (C)

未初始化的 N 维数值数组

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateUninitNumericArray(size_t ndim, size_t *dims,
    mxClassID classid, mxComplexity ComplexFlag);
```

#### 参数

**ndim**
维度数量。如果指定的 `ndim` 值小于 2，`mxCreateUninitNumericArray` 会自动将维度数量设置为 2。

**dims**
维度数组。维度数组中的每个元素包含该维度的数组大小。例如，将 `dims[0]` 设置为 5，`dims[1]` 设置为 7，将创建一个 5x7 的 `mxArray`。通常，`dims` 数组包含 `ndim` 个元素。

**classid**
数组类的标识符，它决定了数值数据在内存中的表示方式。例如，指定 `mxINT16_CLASS` 会导致 `mxArray` 中的每个数值数据表示为一个 16 位有符号整数。

**ComplexFlag**
如果要创建的 `mxArray` 包含虚部数据，请将 `ComplexFlag` 设置为 `mxCOMPLEX`。否则，将 `ComplexFlag` 设置为 `mxREAL`。

#### 返回值

指向已创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中不成功，则返回 `NULL`。如果在 MEX 文件中不成功，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

#### 描述

调用 `mxCreateUninitNumericArray` 创建一个 N 维 `mxArray`，其中所有数据元素都具有 `classid` 指定的数值数据类型。数据元素未被初始化。

`mxCreateUninitNumericArray` 分配动态内存来存储创建的 `mxArray`。调用 `mxDestroyArray` 来释放内存。

下表显示了与 MATLAB 类等效的 C `classid` 值。

| MATLAB 类名 | C classid 值 |
|---|---|
| int8 | mxINT8_CLASS |
| uint8 | mxUINT8_CLASS |
| int16 | mxINT16_CLASS |
| uint16 | mxUINT16_CLASS |
| int32 | mxINT32_CLASS |
| uint32 | mxUINT32_CLASS |
| int64 | mxINT64_CLASS |
| uint64 | mxUINT64_CLASS |
| single | mxSINGLE_CLASS |
| double | mxDOUBLE_CLASS |

#### 另请参阅

mxDestroyArray, mxCreateUninitNumericMatrix, mxCreateNumericArray

#### 版本历史

在 R2015a 中引入

### mxCreateUninitNumericMatrix (C)

未初始化的 2 维数值矩阵

#### C 语法

```c
#include "matrix.h"
mxArray *mxCreateUninitNumericMatrix(size_t m, size_t n,
    mxClassID classid, mxComplexity ComplexFlag);
```

#### 参数

**m**
行数

**n**
列数

**classid**
数组类的标识符，它决定了数值数据在内存中的表示方式。例如，指定 `mxINT16_CLASS` 会导致 `mxArray` 中的每个数值数据表示为一个 16 位有符号整数。

**ComplexFlag**
如果要创建的 `mxArray` 包含虚部数据，请将 `ComplexFlag` 设置为 `mxCOMPLEX`。否则，将 `ComplexFlag` 设置为 `mxREAL`。

#### 返回值

如果成功，返回指向已创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中不成功，则返回 `NULL`。如果在 MEX 文件中不成功，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcreateuninitnumericmatrix.c

#### 描述

调用 `mxCreateUninitNumericMatrix` 创建一个 2 维 `mxArray`，其中所有数据元素都具有 `classid` 指定的数值数据类型。数据元素未被初始化。

`mxCreateUninitNumericMatrix` 分配动态内存来存储创建的 `mxArray`。调用 `mxDestroyArray` 来释放内存。

下表显示了与 MATLAB 类等效的 C `classid` 值。

| MATLAB 类名 | C classid 值 |
|---|---|
| int8 | mxINT8_CLASS |
| uint8 | mxUINT8_CLASS |
| int16 | mxINT16_CLASS |
| uint16 | mxUINT16_CLASS |
| int32 | mxINT32_CLASS |
| uint32 | mxUINT32_CLASS |
| int64 | mxINT64_CLASS |
| uint64 | mxUINT64_CLASS |
| single | mxSINGLE_CLASS |
| double | mxDOUBLE_CLASS |

#### 另请参阅

mxDestroyArray, mxCreateUninitNumericArray, mxCreateNumericMatrix

#### 版本历史

在 R2015a 中引入

### mxDestroyArray (C)

释放由 MXCREATE* 函数分配的动态内存

#### C 语法

```c
#include "matrix.h"
void mxDestroyArray(mxArray *pm);
```

#### 描述

`mxDestroyArray` 释放指定 `mxArray` 的内存，包括：

- `mxArray` 的特征字段，例如大小（m 和 n）和类型
- 关联的数据数组，例如稀疏数组的 `ir` 和 `jc`
- 结构体数组的字段
- 元胞数组的元胞

不要对以下 `mxArray` 调用 `mxDestroyArray`：

- 在 MEX 文件的左侧参数中返回的
- 由 `mxGetField` 或 `mxGetFieldByNumber` 函数返回的
- 由 `mxGetCell` 函数返回的

#### 输入参数

**pm — mxArray 指针**
`mxArray *`

指向要释放的 `mxArray` 的指针，指定为 `mxArray *`。如果 `pm` 是 `NULL` 指针，则函数不执行任何操作。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- matrixDivide.c
- matrixDivideComplex.c
- sincall.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexcallmatlab.c
- mexgetarray.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxisclass.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCalloc | mxMalloc | mxFree | mexMakeArrayPersistent | mexMakeMemoryPersistent

### mxDestroyArray (Fortran)

释放由 MXCREATE* 函数分配的动态内存

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxDestroyArray(pm)
mwPointer pm
```

#### 描述

`mxDestroyArray` 释放指定 `mxArray` 的内存，包括：

- `mxArray` 的特征字段，例如大小（m 和 n）和类型
- 关联的数据数组，例如稀疏数组的 `ir` 和 `jc`
- 结构体数组的字段
- 元胞数组的元胞

不要对以下 `mxArray` 调用 `mxDestroyArray`：

- 在 MEX 文件的左侧参数中返回的
- 由 `mxGetField` 或 `mxGetFieldByNumber` 函数返回的
- 由 `mxGetCell` 函数返回的

#### 输入参数

**pm — mxArray 指针**
`mwPointer`

指向要释放的 `mxArray` 的指针，指定为 `mwPointer`。如果 `pm` 是 0，则函数不执行任何操作。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- sincall.F

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcreatecellmatrixf.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxCalloc | mxMalloc | mxFree | mexMakeArrayPersistent | mexMakeMemoryPersistent

### mxDuplicateArray (C 和 Fortran)

创建数组的深拷贝

#### C 语法

```c
#include "matrix.h"
mxArray *mxDuplicateArray(const mxArray *in);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxDuplicateArray(in)
mwPointer in
```

#### 参数

**in**
指向要复制的 `mxArray` 的指针

#### 返回值

指向已创建的 `mxArray` 的指针。如果在独立（非 MEX 文件）应用程序中不成功，C 中返回 `NULL`（Fortran 中返回 0）。如果在 MEX 文件中不成功，MEX 文件将终止并将控制权返回给 MATLAB 提示符。当没有足够的空闲堆空间来创建 `mxArray` 时，函数将不成功。

#### 描述

`mxDuplicateArray` 创建数组的深拷贝，并返回指向副本的指针。深拷贝是指所有级别的数据都被复制的副本。例如，元胞数组的深拷贝会复制每个元胞以及每个元胞的内容（如果有）。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- phonebook.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcreatecellmatrix.c
- mxcreatecellmatrixf.F
- mxgetinf.c
- mxsetdimensions.c
- mxsetdimensionsf.F
- mxsetnzmax.c

#### 版本历史

在 R2006a 之前引入

### mxFree（C 和 Fortran）

释放由 `mxCalloc`、`mxMalloc`、`mxRealloc`、`mxArrayToString` 或 `mxArrayToUTF8String` 函数分配的动态内存

#### C 语法

```
#include "matrix.h"
void mxFree(void *ptr);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxFree(ptr)
mwPointer ptr
```

#### 参数

ptr
指向由 `mxCalloc`、`mxMalloc` 或 `mxRealloc` 分配的任何内存块起始位置的指针。如果 `ptr` 是一个空指针，则该函数不执行任何操作。

#### 描述

`mxFree` 使用 MATLAB 内存管理设施释放堆空间。此函数确保在错误和中止（Ctrl+C）条件下进行正确的内存管理。

要在 C MATLAB 应用程序中释放堆空间，请调用 `mxFree` 而不是 ANSI C 的 `free` 函数。

在 MEX 文件中（但不包括 MAT 或引擎独立应用程序），MATLAB 内存管理设施维护一个由以下函数分配的所有内存的列表：

- `mxCalloc`
- `mxMalloc`
- `mxRealloc`
- `mxArrayToString`
- `mxArrayToUTF8String`

当 MEX 文件完成且控制权返回到 MATLAB 提示符时，内存管理设施会自动释放由该 MEX 文件管理的所有内存块。`mxFree` 还会从内存管理块列表中移除该内存块。

当 `mxFree` 出现在 MAT 或引擎独立 MATLAB 应用程序中时，它只是释放从地址 `ptr` 开始的连续堆空间。

在 MEX 文件中，您对 `mxFree` 的使用取决于指定的内存块是持久的还是非持久的。默认情况下，由 `mxCalloc`、`mxMalloc`、`mxRealloc`、`mxArrayToString` 和 `mxArrayToUTF8String` 创建的内存块是非持久的。每当 MEX 文件完成时，内存管理设施会自动释放所有非持久内存。因此，即使您不调用 `mxFree`，MATLAB 也会为您处理内存释放。尽管如此，在使用完内存后释放它仍然是良好的编程实践。这样做通常会使整个系统运行得更高效。

如果应用程序调用 `mexMakeMemoryPersistent`，则指定的内存块将变为持久的。当 MEX 文件完成时，内存管理设施不会释放持久内存块。因此，释放持久内存块的唯一方法是调用 `mxFree`。通常，MEX 文件会调用 `mexAtExit` 来注册一个清理处理程序。清理处理程序会调用 `mxFree`。

不要对由矩阵库 API 中任何其他函数创建的 `mxArray` 使用 `mxFree`。请改用 `mxDestroyArray`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c
- mxcreatecharmatrixfromstr.c
- mxIsfinite.c
- mxmalloc.c
- mxsetdimensions.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- phonebook.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 另请参阅

`mexAtExit`、`mexMakeArrayPersistent`、`mexMakeMemoryPersistent`、`mxCalloc`、`mxDestroyArray`、`mxMalloc`、`mxRealloc`、`mxArrayToString`、`mxArrayToUTF8String`

#### 版本历史

**在 R2006a 之前引入**

### mxGetCell（C 和 Fortran）

指向元胞数组中元素的指针

#### C 语法

```
#include "matrix.h"
mxArray *mxGetCell(const mxArray *pm, mwIndex index);
```

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetCell(pm, index)
mwPointer pm
mwIndex index
```

#### 参数

pm
    指向元胞 mxArray 的指针
index
    从第一个元素到所需元素之间的元胞 mxArray 中的元素数量。有关如何在多维元胞数组中计算索引的详细信息，请参阅 `mxCalcSingleSubscript`。

#### 返回值

如果成功，返回指向第 i 个元胞 mxArray 的指针。否则，在 C 中返回 `NULL`（在 Fortran 中返回 `0`）。失败的原因包括：

* 指定了尚未填充的元胞数组元素的索引。
* 指定的 `pm` 未指向元胞 mxArray。
* 指定的索引指向超出 mxArray 边界的元素。
* 堆空间不足。

不要对 `mxGetCell` 函数返回的 mxArray 调用 `mxDestroyArray`。

#### 描述

调用 `mxGetCell` 以获取指向元胞 mxArray 中索引元素所持有的 mxArray 的指针。

> 注意 MEX 文件的输入是常量只读 mxArray。不要修改输入。使用 `mxSetCell*` 或 `mxSetField*` 函数修改 MATLAB 参数的元胞或字段会导致不可预测的结果。

#### 示例

请参阅 matlabroot/extern/examples/mex 中的以下示例：

- explore.c

#### 另请参阅

`mxCreateCellArray`、`mxIsCell`、`mxSetCell`

#### 版本历史

在 R2006a 之前引入

### mxGetChars（C）

指向字符数组数据的指针

#### C 语法

```
#include "matrix.h"
mxChar *mxGetChars(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针

#### 返回值

指向 mxArray 中第一个字符的指针。如果指定的数组不是字符数组，则返回 `NULL`。

#### 描述

调用 `mxGetChars` 以访问 `array_ptr` 所指向的 mxArray 中的第一个字符。一旦获得起始地址，您就可以访问 mxArray 中的任何其他元素。

#### 另请参阅

`mxGetString`

#### 版本历史

在 R2006a 之前引入

### mxGetClassID（C）

mxArray 的类

#### C 语法

```
#include "matrix.h"
mxClassID mxGetClassID(const mxArray *pm);
```

#### 描述

使用 `mxGetClassId` 来确定 mxArray 的类。mxArray 的类标识了 mxArray 所持有的数据类型。例如，如果 `pm` 指向一个逻辑 mxArray，则 `mxGetClassId` 返回 `mxLOGICAL_CLASS`（在 C 中）。

`mxGetClassId` 类似于 `mxGetClassName`，不同之处在于前者返回类的整数标识符，而后者返回类的字符串。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 输出参数

**ID — 类的数字标识符**
`mxClassID`

mxArray 类（类别）的数字标识符，指定为 `mxClassID`。有关 C 语言类标识符的列表，请参阅 `mxClassID` 函数。对于用户定义的类型，`mxGetClassId` 返回一个唯一值来标识数组内容的类。使用 `mxIsClass` 来确定数组是否属于特定的用户定义类型。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- phonebook.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxClassID` | `mxGetClassName` | `mxIsClass`

### mxGetClassName（C）

mxArray 的类（字符串形式）

> **注意** 对于未使用 `classdef` 语句定义的类，请使用 `mxGetClassName`。

#### C 语法

```
#include "matrix.h"
const char *mxGetClassName(const mxArray *pm);
```

#### 描述

`mxGetClassName` 返回 mxArray 的类。该类标识了 mxArray 所持有的数据类型。例如，如果 `pm` 指向一个逻辑 mxArray，则 `mxGetClassName` 返回 `logical`。

`mxGetClassID` 函数与 `mxGetClassName` 函数类似。

- `mxGetClassID` 返回类的整数标识符，如 `mxClassID` 中所述。
- `mxGetClassName` 返回类的字符串，如 `mxIsClass` 中所述。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 输出参数

**name — 类名**
`const char*`

类名，指定为 `const char*`。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- mexfunction.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxisclass.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxGetClassID` | `mxIsClass`

### mxGetClassID（Fortran）

mxArray 的类

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxGetClassID(pm)
mwPointer pm
```

#### 描述

使用 `mxGetClassId` 来确定 mxArray 的类。mxArray 的类标识了 mxArray 所持有的数据类型。例如，如果 `pm` 指向一个逻辑 mxArray，则 `mxGetClassId` 返回 `mxLOGICAL_CLASS`（在 C 中）。

`mxGetClassId` 类似于 `mxGetClassName`，不同之处在于前者返回类的整数标识符，而后者返回类的字符串。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 输出参数

**ID — 类的数字标识符**
`integer*4`

mxArray 类（类别）的数字标识符，指定为 `integer*4`。对于用户定义的类型，`mxGetClassId` 返回一个唯一值来标识数组内容的类。使用 `mxIsClass` 来确定数组是否属于特定的用户定义类型。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxClassIDFromClassName` | `mxGetClassName` | `mxIsClass`

### mxGetClassName (Fortran)

mxArray 的类（以字符串形式表示）

> **注意** 对于未使用 `classdef` 语句定义的类，请使用 `mxGetClassName`。

#### Fortran 语法

```
#include "fintrf.h"
character*(*) mxGetClassName(pm)
mwPointer pm
```

#### 描述

`mxGetClassName` 返回 `mxArray` 的类。该类标识了 `mxArray` 所持有的数据类型。例如，如果 `pm` 指向一个逻辑 `mxArray`，`mxGetClassName` 将返回 `logical`。

`mxGetClassName` 函数与 `mxGetClassID` 函数类似。

- `mxGetClassName` 以字符串形式返回类，如 `mxIsClass` 中所述。
- `mxGetClassID` 以整数标识符形式返回类，如 `mxClassID` 中所述。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 `mxArray` 数组的指针，指定为 `mwPointer`。

#### 输出参数

**name — 类名**
`character*(*)`

类名，指定为 `character*(*)`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxGetClassID` | `mxIsClass`

### mxGetData (C)

非数值 mxArray 中的数据元素

> **注意** 不建议对数值数组使用 mxGetData。请改用类型化的数据访问函数。有关更多信息，请参阅“兼容性注意事项”。

#### C 语法

```
#include "matrix.h"
void *mxGetData(const mxArray *pm);
```

#### 描述

仅对非数值数组使用 mxGetData 来获取数据元素。

对于数值数组，MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”
- 示例 explore.c

要构建 MEX 文件，请使用 -R2018a 选项调用 mex。

#### 输入参数

**pm — 指向非数值 MATLAB 数组的指针**
`mxArray *`

指向非数值 MATLAB 数组的指针，指定为 `mxArray *`。

#### 输出参数

**pa — 指向数据数组的指针**
`void * | NULL`

指向 mxArray 内数据数组的指针，指定为 `void *`。由于 void 指针指向一个没有类型的值，请将返回值强制转换为与 pm 指定的类型匹配的指针类型。有关 MATLAB 类型到其等效 C 类型的映射信息，请参阅 mxClassID。

如果 pm 为 NULL，则函数返回 NULL。

#### 版本历史

**在 R2006a 之前引入**

##### R2018a：对于复数数值 mxArray，强制转换 mxGetData 返回值取决于构建选项

行为在 R2018a 中发生了变化

`mxGetData` 函数返回一个 void 指针。您的代码必须声明一个与 `mxArray` 输入参数指定的类型匹配的指针类型。使用 `mxClassID` 选择正确的类型。对于复数数值输入，正确的类型取决于用于创建 MEX 文件的构建选项。

如果您使用默认的特定于发行版的选项 (-R2017b) 构建 MEX 文件，则函数返回指向纯实数值第一个元素的指针。

如果您使用 -R2018a 选项构建 MEX 文件，则：

- 当输入参数 pm 指向一个实数 MATLAB 数组时，函数返回指向数据第一个元素的指针。
- 当 pm 是一个复数数组时，函数返回指向交错实部和虚部值第一个元素的指针，而不是指向纯实数值的指针。

#### 另请参阅

mxClassID

#### 主题

- explore.c
- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxGetData (Fortran)

非数值 mxArray 中的数据元素

> **注意** 不建议对数值数组使用 mxGetData。请改用类型化的数据访问函数。有关更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetData(pm)
mwPointer pm
```

#### 描述

仅对非数值数组使用 mxGetData 来获取数据元素。

对于数值数组，MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”

要构建 MEX 文件，请使用 -R2018a 选项调用 mex。

#### 输入参数

**pm — 指向非数值 MATLAB 数组的指针**
`mwPointer`

指向非数值 MATLAB 数组的指针，指定为 `mwPointer`。

#### 输出参数

**pa — 指向数据数组的指针**
`mwPointer | 0`

指向 mxArray 内数据数组的指针，指定为 `mwPointer`。由于 void 指针指向一个没有类型的值，请将返回值强制转换为与 pm 指定的类型匹配的指针类型。

要从返回的指针复制值，请使用 `mxCopyPtrTo*` 函数之一。例如：

```
C       获取 mxArray pm 中的数据
        mxCopyPtrToReal8(mxGetData(pm),data,
     +                   mxGetNumberOfElements(pm))
```

如果 pm 为 0，则函数返回 0。

#### 版本历史

在 R2006a 之前引入

##### R2018b：对于复数数值 mxArray，强制转换 mxGetData 返回值取决于构建选项

*行为在 R2018b 中发生了变化*

mxGetData 函数返回 mwPointer。您的代码必须声明一个与 mxArray 输入参数指定的类型匹配的指针类型。对于复数数值输入，正确的类型取决于用于创建 MEX 文件的构建选项。

如果您使用默认的特定于发行版的选项 (-R2017b) 构建 MEX 文件，则函数返回指向纯实数值第一个元素的指针。

如果您使用 -R2018a 选项构建 MEX 文件，则：

- 当输入参数 pm 指向一个实数 MATLAB 数组时，函数返回指向数据第一个元素的指针。
- 当 pm 是一个复数数组时，函数返回指向交错实部和虚部值第一个元素的指针，而不是指向纯实数值的指针。

#### 另请参阅

#### 主题

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxGetDimensions (C)

指向维度数组的指针

#### C 语法

```
#include "matrix.h"
const mwSize *mxGetDimensions(const mxArray *pm);
```

#### 描述

mxGetDimensions 返回指向维度数组第一个元素的指针。维度数组中的每个整数代表特定维度中的元素数量。该数组不以 NULL 结尾。

使用 mxGetDimensions 来确定 pm 指向的 mxArray 的每个维度中有多少元素。调用 mxGetNumberOfDimensions 来获取 mxArray 中的维度数量。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c
- mxgeteps.c
- mxisfinite.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- findnz.c
- phonebook.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetNumberOfDimensions

### mxGetDimensions (Fortran)

指向维度数组的指针

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetDimensions(pm)
mwPointer pm
```

#### 描述

mxGetDimensions 返回指向维度数组第一个元素的指针。维度数组中的每个整数代表特定维度中的元素数量。该数组不以 NULL 结尾。

使用 mxGetDimensions 来确定 pm 指向的 mxArray 的每个维度中有多少元素。调用 mxGetNumberOfDimensions 来获取 mxArray 中的维度数量。

要将值复制到 Fortran，请按如下方式使用 mxCopyPtrToInteger4：

```
C       获取 mxArray pm 的维度
        mxCopyPtrToInteger4(mxGetDimensions(pm), dims,
     +                      mxGetNumberOfDimensions(pm))
```

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetNumberOfDimensions

### mxGetElementSize (C)

存储每个数据元素所需的字节数

> **注意** 对于使用交错复数 API 构建的复数 `mxArray`，`mxGetElementSize` 返回的值是分离复数 API 中该函数返回值的两倍。更多信息，请参阅“兼容性注意事项”。

#### C 语法

```
#include "matrix.h"
size_t mxGetElementSize(const mxArray *pm);
```

#### 描述

调用 `mxGetElementSize` 以确定 `mxArray` 中每个数据元素的字节数。例如，如果 `mxArray` 的 MATLAB 类是 `int16`，则 `mxArray` 将每个数据元素存储为 16 位（2 字节）有符号整数。因此，`mxGetElementSize` 返回 2。

当使用非 MATLAB 例程操作数据元素时，`mxGetElementSize` 非常有用。例如，C 函数 `memcpy` 需要您打算复制的元素的大小。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 `mxArray` 的指针，指定为 `const mxArray*`。

#### 输出参数

**nbytes — 字节数**
`size_t | 0`

存储指定 `mxArray` 的一个元素所需的字节数，以 `size_t` 形式返回。

如果 `pm` 是复数数值，则输出参数中的数据取决于您使用的 C 矩阵 API 版本。

- 如果您使用交错复数 API（`mex -R2018a` 选项）构建，则返回值为 `sizeof(std::complex<T>)`，其中 `T` 是数组的数据类型。
- 如果您使用分离复数 API（`mex -R2017b` 选项）构建，则无论数组是复数还是实数，该函数都返回数组数据类型的字节数。

如果 `pm` 指向一个元胞或结构体，则 `mxGetElementSize` 返回一个指针的大小。该函数不返回每个元胞或结构体字段中所有元素的大小。

失败时返回 0。失败的主要原因是 `pm` 指向一个具有无法识别类的 `mxArray`。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- doubleelement.c
- phonebook.c

#### 版本历史记录

**在 R2006a 之前引入**

**R2018a：** mxGetElementSize 根据构建选项返回不同的值
*行为在 R2018a 中发生更改*

对于复数数值 mxArray，mxGetElementSize 函数根据 mex 构建选项返回不同的值。更多信息，请参阅 nbytes 输出参数。

#### 另请参阅

mxGetM | mxGetN

### mxGetElementSize (Fortran)

存储每个数据元素所需的字节数

> **注意** 对于使用交错复数 API 构建的复数 `mxArray`，`mxGetElementSize` 返回的值是分离复数 API 中该函数返回值的两倍。更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetElementSize(pm)
mwPointer pm
```

#### 描述

调用 `mxGetElementSize` 以确定 `mxArray` 中每个数据元素的字节数。例如，如果 `mxArray` 的 MATLAB 类是 `int16`，则 `mxArray` 将每个数据元素存储为 16 位（2 字节）有符号整数。因此，`mxGetElementSize` 返回 2。

当使用非 MATLAB 例程操作数据元素时，`mxGetElementSize` 非常有用。

> **注意** Fortran 没有与 `size_t` 等效的类型。`mwPointer` 是一个预处理器宏，提供适当的 Fortran 类型。但是，此函数返回的值不是指针。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 `mxArray` 的指针，指定为 `mwPointer`。

#### 输出参数

**nbytes — 字节数**
`integer*4 | 0`

存储指定 `mxArray` 的一个元素所需的字节数，以 `integer*4` 形式返回。

如果 `pm` 是复数数值，则输出参数中的数据取决于您使用的 Fortran 矩阵 API 版本。

- 如果您使用分离复数 API（`mex -R2017b` 选项）构建，则无论数组是复数还是实数，该函数都返回数组数据类型的字节数。
- 如果您使用交错复数 API（`mex -R2018a` 选项）构建，则返回值是数组数据类型字节数的两倍。

如果 pm 指向一个元胞或结构体，则 `mxGetElementSize` 返回一个指针的大小。该函数不返回每个元胞或结构体字段中所有元素的大小。

失败时返回 0。失败的主要原因是 pm 指向一个具有无法识别类的 `mxArray`。

#### 版本历史记录

**在 R2006a 之前引入**

**R2018b：`mxGetElementSize` 根据构建选项返回不同的值**
*行为在 R2018b 中发生更改*

对于复数数值 `mxArray`，`mxGetElementSize` 函数根据 mex 构建选项返回不同的值。更多信息，请参阅 `nbytes` 输出参数。

#### 另请参阅

`mxGetM` | `mxGetN`

### mxGetEps (C 和 Fortran)

EPS 的值

#### C 语法

```
#include "matrix.h"
double mxGetEps(void);
```

#### Fortran 语法

```
real*8 mxGetEps
```

#### 返回值

MATLAB eps 变量的值

#### 描述

调用 mxGetEps 以返回 MATLAB eps 变量的值。此变量保存从 1.0 到下一个最大浮点数的距离。因此，它是浮点精度的度量。MATLAB pinv 和 rank 函数使用 eps 作为默认容差。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的以下示例：

- mxgeteps.c
- mxgetepsf.F

#### 另请参阅

mxGetInf, mxGetNan

#### 版本历史记录

在 R2006a 之前引入

### mxGetField (C 和 Fortran)

根据索引和字段名，获取结构体数组中字段值的指针

#### C 语法

```
#include "matrix.h"
mxArray *mxGetField(const mxArray *pm, mwIndex index, const char *fieldname);
```

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetField(pm, index, fieldname)
mwPointer pm
mwIndex index
character*(*) fieldname
```

#### 参数

pm

指向结构体 mxArray 的指针

index

所需元素的索引。

在 C 中，mxArray 的第一个元素的索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素的索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

fieldname

您要提取其值的字段的名称。

#### 返回值

成功时，返回指向指定字段中指定字段名处的 mxArray 的指针。如果传递了无效参数或没有为指定字段分配值，则在 C 中返回 NULL（在 Fortran 中返回 0）。失败的常见原因包括：

- 指定的数组指针 pm 未指向结构体 mxArray。要确定 pm 是否指向结构体 mxArray，请调用 mxIsStruct。
- 指定的索引超出了 mxArray 的边界。例如，给定一个包含 10 个元素的结构体 mxArray，在 C 中不能指定大于 9 的索引（在 Fortran 中为 10）。
- 指定了不存在的字段名。调用 mxGetFieldNameByNumber 或 mxGetFieldNumber 以获取现有的字段名。
- 堆空间不足。

#### 描述

调用 `mxGetField` 以获取指定字段中指定元素持有的值。用伪 C 术语来说，`mxGetField` 返回以下位置的值：

`pm[index].fieldname`

`mxGetFieldByNumber` 类似于 `mxGetField`。两个函数返回相同的值。唯一的区别在于您指定字段的方式。`mxGetFieldByNumber` 接受字段号作为其第三个参数，而 `mxGetField` 接受字段名作为其第三个参数。

不要对 `mxGetField` 函数返回的 `mxArray` 调用 `mxDestroyArray`。

> **注意** MEX 文件的输入是常量只读 `mxArrays`。不要修改输入。使用 `mxSetCell*` 或 `mxSetField*` 函数修改 MATLAB 参数的元胞或字段会导致不可预测的结果。

在 C 中，调用：

`mxGetField(pa, index, "field_name");`

等效于调用：

`field_num = mxGetFieldNumber(pa, "field_name");`
`mxGetFieldByNumber(pa, index, field_num);`

其中，如果您有一个 1x1 结构体，则 `index` 为 0。

在 Fortran 中，调用：

`mxGetField(pm, index, 'fieldname')`

等效于调用：

`fieldnum = mxGetFieldNumber(pm, 'fieldname')`
`mxGetFieldByNumber(pm, index, fieldnum)`

其中，如果您有一个 1x1 结构体，则 `index` 为 1。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例。

- `matreadstructarray.c`

#### 另请参阅

`mxGetFieldByNumber`, `mxGetFieldNameByNumber`, `mxGetFieldNumber`, `mxGetNumberOfFields`, `mxIsStruct`, `mxSetField`, `mxSetFieldByNumber`

#### 版本历史

在 R2006a 之前引入

### mxGetFieldByNumber（C 和 Fortran）

根据索引和字段编号，从结构体数组中获取字段值的指针

#### C 语法

```c
#include "matrix.h"
mxArray *mxGetFieldByNumber(const mxArray *pm, mwIndex index, int fieldnumber);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetFieldByNumber(pm, index, fieldnumber)
mwPointer pm
mwIndex index
integer*4 fieldnumber
```

#### 参数

pm
    指向结构体 mxArray 的指针

index
    所需元素的索引。

    在 C 中，mxArray 的第一个元素索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

    有关计算索引的更多详细信息，请参阅 mxCalcSingleSubscript。

fieldnumber
    你想要提取其值的字段的位置

    在 C 中，每个元素内的第一个字段编号为 0，第二个字段编号为 1，依此类推。最后一个字段编号为 N-1，其中 N 是字段的数量。

    在 Fortran 中，每个元素内的第一个字段编号为 1，第二个字段编号为 2，依此类推。最后一个字段编号为 N，其中 N 是字段的数量。

#### 返回值

成功时，返回指向所需元素指定字段中 mxArray 的指针。如果传递了无效参数或指定字段没有分配值，则在 C 中返回 NULL（在 Fortran 中返回 0）。常见失败原因包括：

- 指定的数组指针 pm 未指向结构体 mxArray。调用 mxIsStruct 以确定 pm 是否指向结构体 mxArray。
- 指定的索引超出了 mxArray 的边界。例如，给定一个包含 10 个元素的结构体 mxArray，在 C 中不能指定大于 9 的索引（在 Fortran 中不能指定大于 10 的索引）。
- 指定了不存在的字段编号。调用 mxGetFieldNumber 以确定与给定字段名对应的字段编号。

#### 描述

调用 mxGetFieldByNumber 以获取索引元素中指定 fieldnumber 所保存的值。

不要对 mxGetFieldByNumber 函数返回的 mxArray 调用 mxDestroyArray。

> **注意** MEX 文件的输入是只读的常量 mxArray。不要修改输入。使用 mxSetCell* 或 mxSetField* 函数修改 MATLAB 参数的单元格或字段会导致不可预测的结果。

在 C 中，如果你有一个 1x1 的结构体，那么调用：

`mxGetField(pa, index, "field_name");`

等同于调用：

`field_num = mxGetFieldNumber(pa, "field_name");`
`mxGetFieldByNumber(pa, index, field_num);`

其中 index 为 0。

在 Fortran 中，如果你有一个 1x1 的结构体，那么调用：

`mxGetField(pm, index, 'fieldname')`

等同于调用：

`fieldnum = mxGetFieldNumber(pm, 'fieldname')`
`mxGetFieldByNumber(pm, index, fieldnum)`

其中 index 为 1。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- phonebook.c

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxisclass.c

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- explore.c

#### 另请参阅

mxGetField, mxGetFieldNameByNumber, mxGetFieldNumber, mxGetNumberOfFields, mxIsStruct, mxSetField, mxSetFieldByNumber

#### 版本历史

在 R2006a 之前引入

### mxGetFieldNameByNumber（C 和 Fortran）

根据字段编号，从结构体数组中获取字段名的指针

#### C 语法

```c
#include "matrix.h"
const char *mxGetFieldNameByNumber(const mxArray *pm, int fieldnumber);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
character*(*) mxGetFieldNameByNumber(pm, fieldnumber)
mwPointer pm
integer*4 fieldnumber
```

#### 参数

pm
    指向结构体 mxArray 的指针

fieldnumber
    所需字段的位置。例如，在 C 中，要获取第一个字段的名称，请将 fieldnumber 设置为 0；要获取第二个字段的名称，请将 fieldnumber 设置为 1；依此类推。在 Fortran 中，要获取第一个字段的名称，请将 fieldnumber 设置为 1；要获取第二个字段的名称，请将 fieldnumber 设置为 2；依此类推。

#### 返回值

成功时，返回指向第 n 个字段名的指针。失败时，在 C 中返回 NULL（在 Fortran 中返回 0）。常见失败原因包括：

- 指定的数组指针 pm 未指向结构体 mxArray。调用 mxIsStruct 以确定 pm 是否指向结构体 mxArray。
- 指定的 fieldnumber 值超出了结构体 mxArray 中字段数量的边界。在 C 中，fieldnumber 0 代表第一个字段，fieldnumber N-1 代表最后一个字段，其中 N 是结构体 mxArray 中的字段数量。在 Fortran 中，fieldnumber 1 代表第一个字段，fieldnumber N 代表最后一个字段。

#### 描述

调用 mxGetFieldNameByNumber 以获取给定结构体 mxArray 中某个字段的名称。mxGetFieldNameByNumber 的一个典型用法是在循环内调用它，以获取给定 mxArray 中所有字段的名称。

考虑一个初始化为以下内容的 MATLAB 结构体：

```matlab
patient.name = 'John Doe';
patient.billing = 127.00;
patient.test = [79 75 73; 180 178 177.5; 220 210 205];
```

在 C 中，字段编号 0 代表字段 name；字段编号 1 代表字段 billing；字段编号 2 代表字段 test。字段编号不是 0、1 或 2 会导致 mxGetFieldNameByNumber 返回 NULL。

在 Fortran 中，字段编号 1 代表字段 name；字段编号 2 代表字段 billing；字段编号 3 代表字段 test。字段编号不是 1、2 或 3 会导致 mxGetFieldNameByNumber 返回 0。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- phonebook.c

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxisclass.c

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- explore.c

#### 另请参阅

mxGetField, mxGetFieldByNumber, mxGetFieldNumber, mxGetNumberOfFields, mxIsStruct, mxSetField, mxSetFieldByNumber

#### 版本历史

**在 R2006a 之前引入**

### mxGetFieldNumber（C 和 Fortran）

根据字段名，从结构体数组中获取字段编号

#### C 语法

```c
#include "matrix.h"
int mxGetFieldNumber(const mxArray *pm, const char *fieldname);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxGetFieldNumber(pm, fieldname)
mwPointer pm
character*(*) fieldname
```

#### 参数

pm
    指向结构体 mxArray 的指针

fieldname
    结构体 mxArray 中某个字段的名称

#### 返回值

成功时，返回指定 fieldname 的字段编号。在 C 中，第一个字段编号为 0，第二个字段编号为 1，依此类推。在 Fortran 中，第一个字段编号为 1，第二个字段编号为 2，依此类推。失败时，在 C 中返回 -1（在 Fortran 中返回 0）。常见失败原因包括：

- 指定的数组指针 pm 未指向结构体 mxArray。调用 mxIsStruct 以确定 pm 是否指向结构体 mxArray。
- 指定了不存在的字段的 fieldname。

#### 描述

如果你知道字段的名称但不知道其字段编号，请调用 mxGetFieldNumber。反之，如果你知道字段编号但不知道其字段名，请调用 mxGetFieldNameByNumber。

例如，考虑一个初始化为以下内容的 MATLAB 结构体：

```matlab
patient.name = 'John Doe';
patient.billing = 127.00;
patient.test = [79 75 73; 180 178 177.5; 220 210 205];
```

在 C 中，字段 name 的字段编号为 0；字段 billing 的字段编号为 1；字段 test 的字段编号为 2。如果你调用 mxGetFieldNumber 并指定一个不是 name、billing 或 test 的字段名，mxGetFieldNumber 将返回 -1。

如果你有一个 1x1 的结构体，那么调用：

`mxGetField(pa, index, "field_name");`

等同于调用：

`field_num = mxGetFieldNumber(pa, "field_name");`
`mxGetFieldByNumber(pa, index, field_num);`

其中 index 为 0。

在 Fortran 中，字段 name 的字段编号为 1；字段 `billing` 的字段编号为 2；字段 `test` 的字段编号为 3。如果你调用 `mxGetFieldNumber` 并指定一个不是 `name`、`billing` 或 `test` 的字段名，`mxGetFieldNumber` 将返回 0。

如果你有一个 1x1 的结构体，那么调用：

`mxGetField(pm, index, 'fieldname');`

等同于调用：

`fieldnum = mxGetFieldNumber(pm, 'fieldname');`
`mxGetFieldByNumber(pm, index, fieldnum);`

其中 index 为 1。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatestructarray.c`

#### 另请参阅

`mxGetField`, `mxGetFieldByNumber`, `mxGetFieldNameByNumber`, `mxGetNumberOfFields`, `mxIsStruct`, `mxSetField`, `mxSetFieldByNumber`

#### 版本历史

**在 R2006a 之前引入**

### mxGetImagData (C)

数值 mxArray 中的虚部数据元素

> **注意** mxGetImagData 在交错复数 API 中不可用。请改用类型化的数据访问函数。更多信息，请参阅“兼容性注意事项”。

#### C 语法

```c
#include "matrix.h"
void *mxGetImagData(const mxArray *pm);
```

#### 说明

mxGetImagData 函数与 mxGetPi 类似，不同之处在于在 C 中它返回一个 `void *`。更多信息，请参阅 mxGetData 函数的说明。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mxArray *

指向 MATLAB 数组的指针，指定为 `mxArray *`。

#### 输出参数

**pi — 指向复数数据数组的指针**
void * | NULL

指向 mxArray 内部复数数据数组的指针，指定为 `void *`。由于 void 指针指向一个没有类型的值，请将返回值强制转换为与 `pm` 指定的类型相匹配的指针类型。有关 MATLAB 类型到其等效 C 类型的映射信息，请参阅 mxClassID。

如果 `pm` 为 NULL，则函数返回 NULL。
复数支持：是

#### 版本历史记录

**在 R2006a 之前引入**

**R2018a：请勿使用独立复数 API**
*从 R2018a 开始不推荐使用*

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。这些函数会验证输入数组是否为复数且类型正确。更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”
- “将 MEX 文件升级为使用交错复数 API”
- 示例 `explore.c`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018a：使用交错复数 API 构建 `mxGetImagData` 时出错

*从 R2018a 开始出错*

`mxGetImagData` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```bash
mex -R2017b myMexFile.c
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mxClassID`

#### 主题

`explore.c`
“C MEX 文件中的类型化数据访问”
“MEX 函数中对交错复数 API 的 MATLAB 支持”

### mxGetImagData (Fortran)

数值 mxArray 中的虚部数据元素

> **注意** mxGetImagData 在交错复数 API 中不可用。请改用类型化的数据访问函数。更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetImagData(pm)
mwPointer pm
```

#### 说明

mxGetImagData 函数与 mxGetPi 类似，不同之处在于它返回一个 `mwPointer`。更多信息，请参阅 mxGetData 函数的说明。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mwPointer

指向 MATLAB 数组的指针，指定为 `mwPointer`。

#### 输出参数

**pi — 指向复数数据数组的指针**
mwPointer | 0

指向 mxArray 内部复数数据数组的指针，指定为 `mwPointer`。由于 void 指针指向一个没有类型的值，请将返回值强制转换为与 `pm` 指定的类型相匹配的指针类型。

如果 `pm` 为 0，则函数返回 0。
复数支持：是

#### 版本历史记录

**在 R2006a 之前引入**

**R2018b：请勿使用独立复数 API**
*从 R2018b 开始不推荐使用*

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。这些函数会验证输入数组是否为复数且类型正确。更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”
- “将 MEX 文件升级为使用交错复数 API”

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018b：使用交错复数 API 构建 `mxGetImagData` 时出错

*从 R2018b 开始出错*

`mxGetImagData` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```bash
mex -R2017b myMexFile.F
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

#### 主题

“C MEX 文件中的类型化数据访问”
“将 MEX 文件升级为使用交错复数 API”

### mxGetInf (C 和 Fortran)

无穷大的值

#### C 语法

```c
#include "matrix.h"
double mxGetInf(void);
```

#### Fortran 语法

```fortran
real*8 mxGetInf
```

#### 返回值

您系统上无穷大的值。

#### 说明

调用 `mxGetInf` 以返回 MATLAB 内部 `inf` 变量的值。`inf` 是一个表示 IEEE® 算术正无穷大的永久变量。您的系统指定了 `inf` 的值；您无法修改它。

返回无穷大的操作包括：

- 除以 0。例如，5/0 返回无穷大。
- 导致溢出的操作。例如，exp(10000) 返回无穷大，因为结果太大，无法在您的机器上表示。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxgetinf.c

#### 另请参阅

mxGetEps, mxGetNaN

#### 版本历史记录

在 R2006a 之前引入

### mxGetIr (C 和 Fortran)

稀疏矩阵 IR 数组

#### C 语法

```c
#include "matrix.h"
mwIndex *mxGetIr(const mxArray *pm);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetIr(pm)
mwPointer pm
```

#### 参数

pm
    指向稀疏 mxArray 的指针

#### 返回值

如果成功，返回 `ir` 数组中第一个元素的指针；否则在 C 中返回 NULL（在 Fortran 中返回 0）。失败的可能原因包括：

- 指定了一个满（非稀疏）mxArray。
- 指定了一个在 C 中为 NULL（在 Fortran 中为 0）的 `pm` 值。此失败通常意味着之前对 mxCreateSparse 的调用失败。

#### 说明

使用 `mxGetIr` 获取 `ir` 数组的起始地址。`ir` 数组是一个整数数组。`ir` 的长度为 `nzmax`（为稀疏数组分配的存储空间）或 `nnz`（非零矩阵元素的数量）。例如，如果 `nzmax` 等于 100，则 `ir` 数组包含 100 个整数。

`ir` 数组中的每个值表示一个行（偏移 1），可以在该行找到非零元素。（`jc` 数组是一个索引，间接指定可以找到非零元素的列。）

有关 `ir` 和 `jc` 数组的详细信息，请参阅 `mxSetIr` 和 `mxSetJc`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- fulltosparse.c
- fulltosparse.F

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxsetdimensions.c
- mxsetnzmax.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 另请参阅

mxGetJc, mxGetNzmax, mxSetIr, mxSetJc, mxSetNzmax, nzmax, nnz

#### 版本历史记录

在 R2006a 之前引入

### mxGetJc (C 和 Fortran)

稀疏矩阵 JC 数组

#### C 语法

```c
#include "matrix.h"
mwIndex *mxGetJc(const mxArray *pm);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetJc(pm)
mwPointer pm
```

#### 参数

pm
    指向稀疏 mxArray 的指针

#### 返回值

如果成功，返回 jc 数组中第一个元素的指针；否则在 C 中返回 NULL（在 Fortran 中返回 0）。失败的可能原因包括：

- 指定了一个满（非稀疏）mxArray。
- 指定了一个在 C 中为 NULL（在 Fortran 中为 0）的 `pm` 值。此失败通常意味着之前对 mxCreateSparse 的调用失败。

#### 说明

使用 `mxGetJc` 获取 jc 数组的起始地址。jc 数组是一个具有 n +1 个元素的整数数组，其中 n 是稀疏 mxArray 中的列数。jc 数组中的值间接指示包含非零元素的列。有关 jc 数组的详细说明，请参阅 mxSetJc。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- fulltosparse.c
- fulltosparse.F

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxgetnzmax.c
- mxsetdimensions.c
- mxsetnzmax.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 另请参阅

mxGetIr, mxGetNzmax, mxSetIr, mxSetJc, mxSetNzmax

#### 版本历史记录

在 R2006a 之前引入

### mxGetLogicals (C)

指向逻辑数组数据的指针

#### C 语法

```c
#include "matrix.h"
mxLogical *mxGetLogicals(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针

#### 返回值

指向 mxArray 中第一个逻辑元素的指针。如果 mxArray 不是逻辑数组，则结果未指定。

#### 描述

调用 mxGetLogicals 以访问 array_ptr 所指向的 mxArray 中的第一个逻辑元素。一旦获得起始地址，你就可以访问 mxArray 中的任何其他元素。

#### 示例

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxislogical.c

#### 另请参阅

mxCreateLogicalArray, mxCreateLogicalMatrix, mxCreateLogicalScalar, mxIsLogical, mxIsLogicalScalar, mxIsLogicalScalarTrue

#### 版本历史

在 R2006a 之前引入

### mxGetM (C)

mxArray 中的行数

#### C 语法

```c
#include "matrix.h"
size_t mxGetM(const mxArray *pm);
```

#### 描述

mxGetM 返回指定数组中的行数。术语 *行* 始终指数组的第一维，无论数组有多少维。例如，如果 pm 指向一个维度为 8-by-9-by-5-by-3 的四维数组，则 mxGetM 返回 8。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- convec.c
- fulltosparse.c
- matrixDivide.c
- matrixDivideComplex.c
- revord.c
- timestwo.c
- xtimesy.c

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxmalloc.c
- mxsetdimensions.c
- mxgetnzmax.c
- mxsetnzmax.c

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- explore.c
- mexlock.c
- yprime.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetN | mxSetM | mxSetN

### mxGetM (Fortran)

mxArray 中的行数

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetM(pm)
mwPointer pm
```

#### 描述

mxGetM 返回指定数组中的行数。术语 *行* 始终指数组的第一维，无论数组有多少维。例如，如果 pm 指向一个维度为 8-by-9-by-5-by-3 的四维数组，则 mxGetM 返回 8。

> **注意** Fortran 没有与 `size_t` 等效的类型。`mwPointer` 是一个预处理器宏，它提供适当的 Fortran 类型。但是，此函数返回的值不是指针。

#### 输入参数

**pm** — MATLAB 数组
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- convec.F
- dblmat.F
- fulltosparse.F
- matsq.F
- timestwo.F
- xtimesy.F

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matdemo2.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetN | mxSetM | mxSetN

### mxGetN (C)

mxArray 中的列数

#### C 语法

```c
#include "matrix.h"
size_t mxGetN(const mxArray *pm);
```

#### 描述

mxGetN 返回指定 mxArray 中的列数。

如果 pm 是一个 N 维 mxArray，则 mxGetN 是第 2 维到第 N 维的乘积。例如，如果 pm 指向一个维度为 13-by-5-by-4-by-6 的四维 mxArray，则 mxGetN 返回值 120 (5 × 4 × 6)。如果指定的 mxArray 具有超过两个维度，则调用 mxGetDimensions 以了解每个维度中有多少个元素。

如果 pm 指向一个稀疏 mxArray，mxGetN 仍然返回列数，而不是已占用的列数。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- convec.c
- fulltosparse.c
- revord.c
- timestwo.c
- xtimesy.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxmalloc.c
- mxsetdimensions.c
- mxgetnzmax.c
- mxsetnzmax.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c
- mexlock.c
- yprime.c
- matdemo2.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetM | mxGetDimensions | mxSetM | mxSetN

### mxGetN (Fortran)

mxArray 中的列数

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetN(pm)
mwPointer pm
```

#### 描述

mxGetN 返回指定 mxArray 中的列数。

如果 pm 是一个 N 维 mxArray，则 mxGetN 是第 2 维到第 N 维的乘积。例如，如果 pm 指向一个维度为 13-by-5-by-4-by-6 的四维 mxArray，则 mxGetN 返回值 120 (5 × 4 × 6)。如果指定的 mxArray 具有超过两个维度，则调用 mxGetDimensions 以了解每个维度中有多少个元素。

如果 pm 指向一个稀疏 mxArray，mxGetN 仍然返回列数，而不是已占用的列数。

> **注意** Fortran 没有与 `size_t` 等效的类型。`mwPointer` 是一个预处理器宏，它提供适当的 Fortran 类型。但是，此函数返回的值不是指针。

#### 输入参数

**pm** — MATLAB 数组
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的以下示例：

- matdemo2.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetM | mxGetDimensions | mxSetM | mxSetN

### mxGetNaN (C 和 Fortran)

NaN（非数字）的值

#### C 语法

```c
#include "matrix.h"
double mxGetNaN(void);
```

#### Fortran 语法

```fortran
real*8 mxGetNaN
```

#### 返回值

你系统上 NaN（非数字）的值

#### 描述

调用 mxGetNaN 以返回你系统上 NaN 的值。NaN 是 IEEE 算术中对非数字的表示。某些数学运算会返回 NaN 作为结果，例如，

- 0.0/0.0
- Inf-Inf

你的系统指定了非数字的值。你无法修改它。

#### C 示例

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxgetinf.c

#### 另请参阅

mxGetEps, mxGetInf

#### 版本历史

**在 R2006a 之前引入**

### mxGetNumberOfDimensions (C)

mxArray 中的维度数

#### C 语法

```c
#include "matrix.h"
mwSize mxGetNumberOfDimensions(const mxArray *pm);
```

#### 描述

mxGetNumberOfDimensions 返回指定 mxArray 中的维度数。返回的值始终为 2 或更大。

要确定每个维度中有多少个元素，请调用 mxGetDimensions。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- findnz.c
- fulltosparse.c
- phonebook.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c
- mxgeteps.c
- mxIsfinite.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxSetM` | `mxSetN` | `mxGetDimensions`

### mxGetNumberOfDimensions (Fortran)

mxArray 中的维度数

#### Fortran 语法

```fortran
#include "fintrf.h"
mwSize mxGetNumberOfDimensions(pm)
mwPointer pm
```

#### 描述

mxGetNumberOfDimensions 返回指定 mxArray 中的维度数。返回的值始终为 2 或更大。

要确定每个维度中有多少个元素，请调用 mxGetDimensions。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxSetM` | `mxSetN` | `mxGetDimensions`

### mxGetNumberOfElements (C)

数值 mxArray 中的元素数

#### C 语法

```c
#include "matrix.h"
size_t mxGetNumberOfElements(const mxArray *pm);
```

#### 描述

mxGetNumberOfElements 返回指定 mxArray 中的元素数，以 size_t 类型返回。例如，如果数组的维度为 3-by-5-by-10，则 mxGetNumberOfElements 返回数字 150。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- findnz.c
- phonebook.c

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxcalcsinglesubscript.c
- mxgeteps.c
- mxgetinf.c
- mxisfinite.c
- mxsetdimensions.c

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetDimensions | mxGetM | mxGetN | mxGetClassID | mxGetClassName

### mxGetNumberOfElements (Fortran)

数值 mxArray 中的元素数量

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetNumberOfElements(pm)
mwPointer pm
```

#### 描述

mxGetNumberOfElements 返回指定 mxArray 中的元素数量，其返回值为适当的 Fortran 类型。例如，如果数组的维度为 3-by-5-by-10，则 mxGetNumberOfElements 返回数字 150。

> 注意 Fortran 没有与 size_t 等效的类型。mwPointer 是一个预处理器宏，它提供了适当的 Fortran 类型。但是，此函数返回的值不是指针。

#### 输入参数

pm — MATLAB 数组
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的这些示例：

- mxgetepsf.F
- mxsetdimensionsf.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetDimensions | mxGetM | mxGetN | mxGetClassID | mxGetClassName

### mxGetNumberOfFields (C 和 Fortran)

结构体数组中的字段数量

#### C 语法

```
#include "matrix.h"
int mxGetNumberOfFields(const mxArray *pm);
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxGetNumberOfFields(pm)
mwPointer pm
```

#### 参数

pm
    指向结构体 mxArray 的指针

#### 返回值

成功时返回字段数量。失败时返回 0。最常见的失败原因是 pm 不是结构体 mxArray。调用 mxIsStruct 以确定 pm 是否为结构体。

#### 描述

调用 mxGetNumberOfFields 以确定指定结构体 mxArray 中有多少个字段。

一旦你知道了结构体中的字段数量，你就可以遍历每个字段来设置或获取字段值。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的这些示例：

- phonebook.c

请参阅 *matlabroot*/extern/examples/mx 中的这些示例：

- mxisclass.c

请参阅 *matlabroot*/extern/examples/mex 中的这些示例：

- explore.c

#### 另请参阅

mxGetField, mxIsStruct, mxSetField

#### 版本历史

在 R2006a 之前引入

### mxGetNzmax (C 和 Fortran)

IR、PR 和 PI 数组中的元素数量

#### C 语法

```
#include "matrix.h"
mwSize mxGetNzmax(const mxArray *pm);
```

#### Fortran 语法

```
#include "fintrf.h"
mwSize mxGetNzmax(pm)
mwPointer pm
```

#### 参数

pm
指向稀疏 mxArray 的指针

#### 返回值

成功时返回为保存指定稀疏 mxArray 中的非零条目而分配的元素数量。出错时返回不确定的值。最常见的失败原因是 pm 指向一个满（非稀疏）的 mxArray。

#### 描述

使用 mxGetNzmax 获取 nzmax 字段的值。nzmax 字段保存一个整数值，表示 ir、pr 以及（如果存在）pi 数组中的元素数量。nzmax 的值始终大于或等于稀疏 mxArray 中的非零元素数量。此外，nzmax 的值始终小于或等于行数乘以列数。

当你调整稀疏 mxArray 中的非零元素数量时，MATLAB 软件通常会调整 nzmax 字段的值。MATLAB 调整 nzmax 以减少昂贵的重新分配次数并优化其堆空间的使用。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的这些示例：

- mxgetnzmax.c
- mxsetnzmax.c

#### 另请参阅

mxSetNzmax

#### 版本历史

在 R2006a 之前引入

### mxGetPi (C)

（不推荐）mxDOUBLE_CLASS 数组中的虚部数据元素

> **注意** mxGetPi 在交错复数 API 中不可用。请改用 mxGetComplexDoubles。有关更多信息，请参阅“兼容性注意事项”。

#### C 语法

```
#include "matrix.h"
mxDouble *mxGetPi(const mxArray *pm);
```

#### 描述

当使用独立复数 API 构建 MEX 文件时，调用 mxGetPi 以获取 pi 字段的内容。pi 是一个包含 mxArray 虚部数据的数组。仅对 mxDOUBLE_CLASS 类型的数组使用 mxGetPi。对于其他数值 mxArray 类型，请使用 mxGetImagData。

调用 mxIsDouble 以验证 mxArray 类型。调用 mxIsComplex 以确定数据是否为复数。

如果函数的任何输入矩阵是复数，则 MATLAB 会分配所有输入矩阵的虚部。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
`mxArray *`

指向 mxDOUBLE_CLASS 类型的 MATLAB 数组的指针，指定为 mxArray *。
复数支持：是

#### 输出参数

**pi — 指向数据数组的指针**
`mxDouble * | NULL`

指向 mxArray 内数据数组虚部的第一个 mxDouble 元素的指针，指定为 mxDouble *。如果不存在虚部数据或发生错误，该函数返回 NULL。
复数支持：是

#### 版本历史

**在 R2006a 之前引入**

**R2018a：不要使用独立复数 API**
*从 R2018a 开始不推荐使用*

请在交错复数 API 中使用 `mxGetComplexDoubles` 函数，而不是 `mxGetPr` 和 `mxGetPi` 函数。此函数验证输入数组是否为复数且类型为 `mxDOUBLE_CLASS`。

MathWorks 建议你创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”
- “升级 MEX 文件以使用交错复数 API”
- 示例 `convec.c`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018a：使用交错复数 API 构建 `mxGetPi` 时出错

从 R2018a 开始出错

`mxGetPi` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2017b myMexFile.c
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mxGetComplexDoubles`

#### 主题

`convec.c`
“C MEX 文件中的类型化数据访问”
“MEX 函数中对交错复数 API 的 MATLAB 支持”

### mxGetPi (Fortran)

（不推荐）mxDOUBLE_CLASS 数组中的虚部数据元素

> **注意** mxGetPi 在交错复数 API 中不可用。请改用 mxGetComplexDoubles。有关更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetPi(pm)
mwPointer pm
```

#### 描述

当使用独立复数 API 构建 MEX 文件时，调用 mxGetPi 以获取 pi 字段的内容。pi 是一个包含 mxArray 虚部数据的数组。仅对 mxDOUBLE_CLASS 类型的数组使用 mxGetPi。对于其他数值 mxArray 类型，请使用 mxGetImagData。

调用 mxIsDouble 以验证 mxArray 类型。调用 mxIsComplex 以确定数据是否为复数。

如果函数的任何输入矩阵是复数，则 MATLAB 会分配所有输入矩阵的虚部。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mwPointer

指向 mxDOUBLE_CLASS 类型的 MATLAB 数组的指针，指定为 mwPointer。
复数支持：是

#### 输出参数

**pi — 指向数据数组的指针**
mwPointer | 0

指向 mxArray 内数据数组虚部的第一个 mxDouble 元素的指针，指定为 mwPointer。如果不存在虚部数据或发生错误，该函数返回 0。
复数支持：是

#### 版本历史

**在 R2006a 之前引入**

**R2018b：不要使用独立复数 API**
从 R2018b 开始不推荐使用

请在交错复数 API 中使用 `mxGetComplexDoubles` 函数，而不是 `mxGetPr` 和 `mxGetPi` 函数。此函数验证输入数组是否为复数且类型为 `mxDOUBLE_CLASS`。

MathWorks 建议你创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”
- “升级 MEX 文件以使用交错复数 API”
- 示例 `convec.F`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018b：使用交错复数 API 构建 `mxGetPi` 时出错

从 R2018b 开始出错

`mxGetPi` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2017b myMexFile.F
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mxGetComplexDoubles`

#### 主题

`convec.F`
“C MEX 文件中的类型化数据访问”
“MEX 函数中对交错复数 API 的 MATLAB 支持”

### mxGetPr (C)

（不推荐使用）mxDOUBLE_CLASS 数组中的实数数据元素

> **注意** 不推荐使用 mxGetPr。请改用 mxGetDoubles 或 mxGetComplexDoubles。更多信息，请参阅“兼容性注意事项”。

#### C 语法

```c
#include "matrix.h"
mxDouble *mxGetPr(const mxArray *pm);
```

#### 说明

仅对 mxDOUBLE_CLASS 类型的实数数组使用 mxGetPr。对于其他数值 mxArray 类型，请使用“C MEX 文件中的类型化数据访问”函数。对于复数数组，请参阅第 1-0 页关于输出参数 dt 的说明。

调用 mxIsDouble 以验证 mxArray 类型。调用 mxIsComplex 以确定数据是否为实数。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
`mxArray *`

指向 mxDOUBLE_CLASS 类型的 MATLAB 数组的指针，指定为 `mxArray *`。

#### 输出参数

**dt — 指向数据数组的指针**
`mxDouble * | NULL`

指向 mxArray 内数据数组的指针，指定为 `mxDouble *`。输出参数中的数据取决于你使用的 C 矩阵 API 版本：

- 如果你使用独立复数 API（mex -R2017b 选项）构建，则函数返回指向数据实部第一个 mxDouble 元素的指针。
- 如果你使用交错复数 API（mex -R2018a 选项）构建且 pm 是复数，则函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。在非 MEX 文件应用程序中，函数返回 NULL。

如果 pm 为 NULL，则函数返回 NULL。

#### 版本历史记录

**在 R2006a 之前引入**

##### R2018a：不要使用独立复数 API

从 R2018a 开始不推荐使用

对于 mxDOUBLE_CLASS 类型的实数输入数组，请使用交错复数 API 中的 mxGetDoubles 函数。对于 mxDOUBLE_CLASS 类型的复数输入数组，请使用 mxGetComplexDoubles。这些函数会验证输入的类型和复数性。

MathWorks 建议你使用交错复数 API 中的类型化数据访问函数来创建 MEX 文件并更新现有的 MEX 文件。更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “将 MEX 文件升级为使用交错复数 API”
- 示例 xtimesy.c

要构建 MEX 文件，请使用 -R2018a 选项调用 mex。

##### R2018a：在使用交错复数 API 构建的应用程序中对复数 mxArray 调用 mxGetPr 时出现运行时错误

从 R2018a 开始出现错误

请改用 mxGetComplexDoubles 函数，而不是 mxGetPr 和 mxGetPi。更多信息，请参阅第 1-0 页的 dt 输出参数。有关如何更新使用 mxGetPr 的代码的示例，请参阅 convec.c。

#### 另请参阅

mxGetDoubles | mxGetComplexDoubles

#### 主题

- convec.c
- xtimesy.c
- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxGetPr (Fortran)

（不推荐使用）mxDOUBLE_CLASS 数组中的实数数据元素

> 注意 不推荐使用 mxGetPr。请改用 mxGetDoubles 或 mxGetComplexDoubles。更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetPr(pm)
mwPointer pm
```

#### 说明

仅对 mxDOUBLE_CLASS 类型的实数数组使用 mxGetPr。对于其他数值 mxArray 类型，请使用“C MEX 文件中的类型化数据访问”函数。对于复数数组，请参阅关于输出参数 dt 的说明。

调用 mxIsDouble 以验证 mxArray 类型。调用 mxIsComplex 以确定数据是否为实数。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
`mwPointer`

指向 mxDOUBLE_CLASS 类型的 MATLAB 数组的指针，指定为 mwPointer。

#### 输出参数

**dt — 指向数据数组的指针**
`mwPointer | 0`

指向 mxArray 内数据数组的指针，指定为 mwPointer。输出参数中的数据取决于你使用的 Fortran 矩阵 API 版本：

- 如果你使用独立复数 API（mex -R2017b 选项）构建，则函数返回指向数据实部第一个 mxDouble 元素的指针。
- 如果你使用交错复数 API（mex -R2018a 选项）构建且 pm 是复数，则函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。在非 MEX 文件应用程序中，函数返回 0。

如果 pm 为 0，则函数返回 0。

#### 版本历史记录

在 R2006a 之前引入

##### R2018b：不要使用独立复数 API

从 R2018b 开始不推荐使用

对于 mxDOUBLE_CLASS 类型的实数输入数组，请使用交错复数 API 中的 mxGetDoubles 函数。对于 mxDOUBLE_CLASS 类型的复数输入数组，请使用 mxGetComplexDoubles。这些函数会验证输入的类型和复数性。

MathWorks 建议你使用交错复数 API 中的类型化数据访问函数来创建 MEX 文件并更新现有的 MEX 文件。更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “将 MEX 文件升级为使用交错复数 API”
- 示例 xtimesy.F

要构建 MEX 文件，请使用 -R2018a 选项调用 mex。

##### R2018b：在使用交错复数 API 构建的应用程序中对复数 mxArray 调用 mxGetPr 时出现运行时错误

从 R2018b 开始出现错误

请改用 mxGetComplexDoubles 函数，而不是 mxGetPr 和 mxGetPi。更多信息，请参阅 dt 输出参数。有关如何更新使用 mxGetPr 的代码的示例，请参阅 convec.F。

#### 另请参阅

mxGetDoubles | mxGetComplexDoubles

#### 主题

- convec.F
- xtimesy.F
- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxGetProperty (C 和 Fortran)

MATLAB 对象的公共属性值

#### C 语法

```c
#include "matrix.h"
mxArray *mxGetProperty(const mxArray *pa, mwIndex index,
                      const char *propname);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetProperty(pa, index, propname)
mwPointer pa
mwIndex index
character*(*) propname
```

#### 参数

**pa**
指向 mxArray 的指针，该 mxArray 是一个对象。

**index**
对象数组中所需元素的索引。

在 C 中，mxArray 的第一个元素索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

**propname**
你想要提取其值的属性的名称。

#### 返回值

成功时返回指向指定 propname 的 mxArray 的指针。失败时在 C 中返回 NULL（在 Fortran 中返回 0）。失败的常见原因包括：

- 指定了不存在的 propname。
- 指定了非公共的 propname。
- 指定的索引超出了 mxArray 的边界。要测试索引值，请使用 mxGetNumberOfElements 或 mxGetM 和 mxGetN。
- 堆空间不足。

#### 说明

调用 mxGetProperty 以获取指定元素中保存的值。用伪 C 术语来说，mxGetProperty 返回以下位置的值：

`pa[index].propname`

mxGetProperty 会创建值的副本。如果属性占用大量内存，则创建副本可能会引起关注。必须有足够的内存（在堆中）来保存值的副本。

#### 示例

##### 显示 timeseries 对象的 Name 属性

在你的 MATLAB 路径上的文件夹中创建一个 MEX 文件 dispproperty.c。

```c
/*==========================================================
 * dispproperty.c - 显示 timeseries Name 属性
 * 这是一个用于 MATLAB 的 MEX 文件。
 * Copyright 2013 The MathWorks, Inc.
 * 保留所有权利。
 *==========================================================*/

#include "mex.h"

void mexFunction(int nlhs, mxArray *plhs[], int nrhs,
                 const mxArray *prhs[])
{
    /* 检查参数数量是否正确。 */
    if(nrhs!=1) {
        mexErrMsgIdAndTxt( "MATLAB:dispproperty:invalidNumInputs",
                "需要一个输入。");
    } else if(nlhs>1) {
        mexErrMsgIdAndTxt( "MATLAB:dispproperty:maxlhs",
                "输出参数过多。");
    }
    /* 检查是否为 timeseries 对象。 */
    if (!mxIsClass(prhs[0], "timeseries")) {
        mexErrMsgIdAndTxt( "MATLAB:dispproperty:invalidClass",
                "输入必须是 timeseries 对象。");
    }
    plhs[0] = mxGetProperty(prhs[0],0,"Name");

}
```

构建 MEX 文件。

```matlab
mex('-v','dispproperty.c')
```

创建一个 timeseries 对象。

```matlab
ts = timeseries(rand(5, 4),'Name','LaunchData');
```

显示名称。

```matlab
tsname = dispproperty(ts)
```

```
tsname =
    LaunchData
```

##### 更改对象颜色

打开并构建 matlabroot/extern/examples/mex 文件夹中的 mxgetproperty.c MEX 文件。

#### 局限性

-   对于独立应用程序（例如使用 MATLAB 引擎 API 构建的应用程序），不支持 `mxGetProperty`。
-   不支持 `datetime` 类型的属性。

#### 版本历史

在 R2008a 中引入

#### 另请参阅

`mxSetProperty` | `mxGetNumberOfElements` | `mxGetM` | `mxGetN` | “getProperty”（第 1-145 页）

### mxGetScalar（C 和 Fortran）

数组中第一个数据元素的实部

#### C 语法

```
#include "matrix.h"
double mxGetScalar(const mxArray *pm);
```

#### Fortran 语法

```
#include "fintrf.h"
real*8 mxGetScalar(pm)
mwPointer pm
```

#### 参数

pm
指向 `mxArray` 的指针；不能是元胞 `mxArray`、结构体 `mxArray` 或空的 `mxArray`。

#### 返回值

`mxArray` 中第一个实数（非虚数）元素的值。

在 C 中，`mxGetScalar` 返回一个 `double`。如果 `mxArray` 中的实数元素类型不是 `double`，则 `mxGetScalar` 会自动将标量值转换为 `double`。要保留标量的原始数据表示，请将返回值强制转换为所需的数据类型。

如果 `pm` 指向一个稀疏 `mxArray`，则 `mxGetScalar` 返回 `mxArray` 中第一个非零实数元素的值。如果没有非零元素，则函数返回 0。

#### 描述

调用 `mxGetScalar` 以获取 `mxArray` 中第一个实数（非虚数）元素的值。

通常，当 `pm` 指向仅包含一个元素（标量）的 `mxArray` 时，你会调用 `mxGetScalar`。但是，`pm` 也可以指向包含多个元素的 `mxArray`。如果 `pm` 指向包含多个元素的 `mxArray`，则函数返回第一个实数元素的值。例如，如果 `pm` 指向一个二维 `mxArray`，则 `mxGetScalar` 返回 (1,1) 元素的值。如果 `pm` 指向一个三维 `mxArray`，则函数返回 (1,1,1) 元素的值；依此类推。

仅对类型为 `numeric`、`logical` 或 `char` 的非空 `mxArray` 使用 `mxGetScalar`。要测试这些条件，请使用矩阵库函数，如 `mxIsEmpty`、`mxIsLogical`、`mxIsNumeric` 或 `mxIsChar`。

如果 `mxGetScalar` 的输入值类型为 `int64` 或 `uint64`，并且其值大于 `flintmax`，则可能会丢失精度。

#### 示例

参见 `matlabroot/extern/examples/refbook` 中的以下示例：

-   timestwoalt.c
-   xtimesy.c

参见 `matlabroot/extern/examples/mex` 中的以下示例：

-   mexlock.c
-   mexlockf.F

参见 `matlabroot/extern/examples/mx` 中的以下示例：

-   mxsetdimensions.c

#### 另请参阅

`mxGetM`, `mxGetN`, `mxIsScalar`

### mxGetString（C 和 Fortran）

将 `mxChar` 数组转换为 C 风格字符串或 Fortran 字符数组

#### C 语法

```
#include "matrix.h"
int mxGetString(const mxArray *pm, char *str, mwSize strlen);
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxGetString(pm, str, strlen)
mwPointer pm
character*(*) str
mwSize strlen
```

#### 参数

pm
    指向 `mxChar` 数组的指针。

str
    起始位置。`mxGetString` 将字符数据写入 `str`，然后在 C 中，以 NULL 字符终止字符串（遵循 C 字符串的方式）。`str` 可以指向动态或静态内存。

strlen
    `str` 指向的目标缓冲区的大小（以字节为单位）。通常，在 C 中，你将 `strlen` 设置为 `pm` 指向的 `mxArray` 中的元素数量加 1。要获取元素数量，请使用 `mxGetM` 或 `mxGetN`。

    不要与第 1-482 页的“多字节编码字符”一起使用。

#### 返回值

成功时返回 0，或者如果 `strlen == 0` 时返回 0；失败时返回 1。失败的可能原因包括：

-   `mxArray` 不是 `mxChar` 数组。
-   `strlen` 不够大，无法存储整个 `mxArray`。如果是这样，函数返回 1 并截断字符串。

#### 描述

调用 `mxGetString` 将 `mxArray` 的字符数据复制到 C 中的 C 风格字符串或 Fortran 中的字符数组中。复制的数据从 `str` 开始，在 C 中包含不超过 `strlen-1` 个字符（在 Fortran 中不超过 `strlen` 个字符）。在 C 中，C 风格字符串总是以 NULL 字符终止。

如果数组包含多行，则函数将它们逐列复制到单个数组中。

##### 多字节编码字符

仅对使用单字节编码方案表示的字符使用此函数。对于使用多字节编码方案表示的字符，请使用 C 函数 `mxArrayToString`。Fortran 应用程序必须为返回字符串分配足够的空间，以避免可能的截断。

#### 示例

参见 `matlabroot/extern/examples/mx` 中的以下示例：

-   mxmalloc.c

参见 `matlabroot/extern/examples/mex` 中的以下示例：

-   explore.c

参见 `matlabroot/extern/examples/refbook` 中的以下示例：

-   revord.F

#### 另请参阅

`mxArrayToString`, `mxCreateCharArray`, `mxCreateCharMatrixFromStrings`, `mxCreateString`, `mxGetChars`

#### 版本历史

在 R2006a 之前引入

### mxIsCell（C）

确定 mxArray 是否为元胞数组

#### C 语法

```
#include "matrix.h"
bool mxIsCell(const mxArray *pm);
```

#### 描述

如果指定的数组是元胞数组，则 `mxIsCell` 返回逻辑值 1（true）。否则，返回逻辑值 0（false）。

在 C 中，调用 `mxIsCell` 等效于调用：

`mxGetClassID(pm) == mxCELL_CLASS`

> 注意 `mxIsCell` 不回答“这个 mxArray 是元胞数组的一个元胞吗？”这个问题。元胞数组的单个元胞可以是任何类型。

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 `mxArray` 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsClass` | `mxGetClassID`

### mxIsCell（Fortran）

确定 mxArray 是否为元胞数组

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsCell(pm)
mwPointer pm
```

#### 描述

如果指定的数组是元胞数组，则 `mxIsCell` 返回 1。否则，返回 0。

在 Fortran 中，调用 `mxIsCell` 等效于调用：

```
mxGetClassName(pm) .eq. 'cell'
```

> 注意 `mxIsCell` 不回答“这个 mxArray 是元胞数组的一个元胞吗？”这个问题。元胞数组的单个元胞可以是任何类型。

#### 输入参数

pm — MATLAB 数组
mwPointer

指向 `mxArray` 数组的指针，指定为 `mwPointer`。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxIsClass` | `mxGetClassID`

### mxIsChar（C）

确定输入是否为 mxChar 数组

#### C 语法

```
#include "matrix.h"
bool mxIsChar(const mxArray *pm);
```

#### 描述

如果 `pm` 指向一个 `mxChar` 数组，则 `mxIsChar` 返回逻辑值 1（true）。否则，返回逻辑值 0（false）。

在 C 中，调用 `mxIsChar` 等效于调用：

`mxGetClassID(pm) == mxCHAR_CLASS`

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 `mxArray` 数组的指针，指定为 `const mxArray*`。

#### 示例

参见 matlabroot/extern/examples/refbook 中的以下示例：

-   phonebook.c
-   revord.c

参见 matlabroot/extern/examples/mx 中的以下示例：

-   mxcreatecharmatrixfromstr.c
-   mxmalloc.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsClass` | `mxGetClassID`

### mxIsChar（Fortran）

确定输入是否为 mxChar 数组

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsChar(pm)
mwPointer pm
```

#### 描述

如果 `pm` 指向一个 `mxChar` 数组，则 `mxIsChar` 返回 1。否则，返回 0。

在 Fortran 中，调用 `mxIsChar` 等效于调用：

```
mxGetClassName(pm) .eq. 'char'
```

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 `mxArray` 数组的指针，指定为 `mwPointer`。

#### 示例

参见 matlabroot/extern/examples/eng_mat 中的以下示例：

-   matdemo1.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

`mxIsClass` | `mxGetClassID`

### mxIsClass（C）

确定 mxArray 是否为指定类的对象

#### C 语法

```
#include "matrix.h"
bool mxIsClass(const mxArray *pm, const char *classname);
```

#### 返回值

如果 `pm` 指向一个类别为 `classname` 的数组，则返回逻辑值 1（true），否则返回逻辑值 0（false）。

#### 描述

每个 `mxArray` 都被标记为某种类型。如果 `mxArray` 是指定类型，则 `mxIsClass` 返回逻辑值 1（true）。否则，函数返回逻辑值 0（false）。

MATLAB 不检查该类是否派生自基类。

在 C 中：

`mxIsClass(pm, "double");`

等效于调用以下任一形式：

`mxIsDouble(pm);`
`strcmp(mxGetClassName(pm, "double")==0;`

使用 `mxIsDouble` 形式更高效。

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 `mxArray` 数组的指针，指定为 `const mxArray*`。

**classname — 要测试的数组类别**
const char*

要测试的数组类别，指定为 `const char*`。使用以下预定义常量之一。不要将 `classname` 指定为整数标识符。

| classname 的值 | 对应的类 |
|---|---|
| cell | mxCELL_CLASS |
| char | mxCHAR_CLASS |
| double | mxDOUBLE_CLASS |

## 1 API 参考

| classname 的值 | 对应的类 |
|---|---|
| function_handle | mxFUNCTION_CLASS |
| int8 | mxINT8_CLASS |
| int16 | mxINT16_CLASS |
| int32 | mxINT32_CLASS |
| int64 | mxINT64_CLASS |
| logical | mxLOGICAL_CLASS |
| single | mxSINGLE_CLASS |
| struct | mxSTRUCT_CLASS |
| uint8 | mxUINT8_CLASS |
| uint16 | mxUINT16_CLASS |
| uint32 | mxUINT32_CLASS |
| uint64 | mxUINT64_CLASS |
| <class_name>，表示特定 MATLAB 自定义对象的名称。您也可以指定自己的类名。 | <class_id> |
| unknown | mxUNKNOWN_CLASS |

#### 示例

请参阅 *matlabroot*/extern/examples/mx 中的这些示例：

- mxisclass.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxClassID | mxGetClassID | mxIsEmpty | mxGetClassName

### mxIsClass (Fortran)

确定 mxArray 是否为指定类的对象

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsClass(pm, classname)
mwPointer pm
character*(*) classname
```

#### 描述

每个 mxArray 都被标记为某种类型。如果 mxArray 是指定类型，则 mxIsClass 返回 1。否则，该函数返回 0。

MATLAB 不检查该类是否派生自基类。

在 Fortran 中：

mxIsClass(pm, 'double')

等效于调用以下任一函数：

mxIsDouble(pm)
mxGetClassName(pm) .eq. 'double'

使用 mxIsDouble 形式效率更高。

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

**classname — 要测试的数组类别**
character*(*)

要测试的数组类别，指定为 character*(*)。使用这些预定义常量之一。不要将 classname 指定为整数标识符。

| classname 的值 | 对应的类 |
|---|---|
| cell | mxCELL_CLASS |
| char | mxCHAR_CLASS |
| double | mxDOUBLE_CLASS |
| function_handle | mxFUNCTION_CLASS |
| int8 | mxINT8_CLASS |
| int16 | mxINT16_CLASS |
| int32 | mxINT32_CLASS |
| int64 | mxINT64_CLASS |
| logical | mxLOGICAL_CLASS |
| single | mxSINGLE_CLASS |
| struct | mxSTRUCT_CLASS |
| uint8 | mxUINT8_CLASS |
| uint16 | mxUINT16_CLASS |
| uint32 | mxUINT32_CLASS |
| uint64 | mxUINT64_CLASS |
| <class_name>，表示特定 MATLAB 自定义对象的名称。您也可以指定自己的类名。 | <class_id> |
| unknown | mxUNKNOWN_CLASS |

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxClassIDFromClassName | mxGetClassID | mxIsEmpty

### mxIsComplex (C)

确定数据是否为复数

#### C 语法

```
#include "matrix.h"
bool mxIsComplex(const mxArray *pm);
```

#### 描述

使用 mxIsComplex 确定是否为 mxArray 分配了虚部。如果 mxArray 没有任何虚数数据，则虚数指针 pi 为 NULL。如果 mxArray 是复数，则 pi 指向一个数字数组。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxisfinite.c
- mxgetinf.c

请参阅 `matlabroot/extern/examples/refbook` 中的这些示例：

- convec.c
- phonebook.c

请参阅 `matlabroot/extern/examples/mex` 中的这些示例：

- explore.c
- yprime.c
- mexlock.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsNumeric`

### mxIsComplex (Fortran)

确定数据是否为复数

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsComplex(pm)
mwPointer pm
```

#### 描述

如果为 mxArray 分配了虚部，则 mxIsComplex 返回 1。如果 mxArray 没有任何虚数数据，则该函数返回 0。如果 mxArray 是复数，则 pi 指向一个数字数组。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 mwPointer。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的这些示例：

- convec.F
- fulltosparse.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsNumeric

### mxIsDouble (C)

确定 mxArray 是否以双精度浮点数表示数据

#### C 语法

```
#include "matrix.h"
bool mxIsDouble(const mxArray *pm);
```

#### 描述

如果 mxArray 将其真实数据和虚数数据存储为双精度浮点数，则 mxIsDouble 返回逻辑值 1（真）。否则，它返回逻辑值 0（假）。

旧版本的 MATLAB 将所有 mxArray 数据存储为双精度浮点数。但是，从 MATLAB 版本 5 软件开始，MATLAB 可以将真实数据和虚数数据存储为其他数值格式。

在 C 中，调用 mxIsDouble 等效于调用：

```
mxGetClassID(pm) == mxDOUBLE_CLASS
```

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的这些示例：

- fulltosparse.c

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxgeteps.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID

### mxIsDouble (Fortran)

确定 mxArray 是否以双精度浮点数表示数据

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsDouble(pm)
mwPointer pm
```

#### 描述

如果 mxArray 将其真实数据和虚数数据存储为双精度浮点数，则 mxIsDouble 返回 1。否则，它返回 0。

旧版本的 MATLAB 将所有 mxArray 数据存储为双精度浮点数。但是，从 MATLAB 版本 5 软件开始，MATLAB 可以将真实数据和虚数数据存储为其他数值格式。

在 Fortran 中，调用 mxIsDouble 等效于调用：

```
mxGetClassName(pm) .eq. 'double'
```

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的这些示例：

- fulltosparse.F

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxgetepsf.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsClass` | `mxGetClassID`

### mxIsEmpty (C)

确定 mxArray 是否为空

#### C 语法

```
#include "matrix.h"
bool mxIsEmpty(const mxArray *pm);
```

#### 描述

如果 mxArray 为空，则 mxIsEmpty 返回逻辑值 1（真）。否则，它返回逻辑值 0（假）。如果 mxArray 的任何维度大小为 0，则该数组为空。

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 mxArray 数组的指针，指定为 const mxArray*。

#### 示例

请参阅 *matlabroot*/extern/examples/mx 中的这些示例：

- mxisfinite.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass

### mxIsEmpty (Fortran)

确定 mxArray 是否为空

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsEmpty(pm)
mwPointer pm
```

#### 描述

如果 mxArray 为空，则 mxIsEmpty 返回 1。否则，它返回 0。如果 mxArray 的任何维度大小为 0，则该数组为空。

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass

### mxIsFinite (C 和 Fortran)

确定输入是否为有限值

#### C 语法

```
#include "matrix.h"
bool mxIsFinite(double value);
```

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxIsFinite(value)
real*8 value
```

#### 参数

value
要测试的双精度浮点数

#### 返回值

如果 value 是有限值，则返回逻辑值 1（真），否则返回逻辑值 0（假）。

#### 描述

调用 mxIsFinite 以确定 value 是否为有限值。如果一个数大于 -Inf 且小于 Inf，则该数是有限的。

#### 示例

请参阅 matlabroot/extern/examples/mx 中的这些示例：

- mxisfinite.c

#### 另请参阅

mxIsInf, mxIsNan

#### 版本历史

在 R2006a 之前引入

### mxIsFromGlobalWS (C)

确定 mxArray 是否从 MATLAB 全局工作区复制

#### C 语法

```
#include "matrix.h"
bool mxIsFromGlobalWS(const mxArray *pm);
```

#### 描述

如果数组是从全局工作区复制出来的，则该函数返回逻辑值 1（真）。否则，它返回逻辑值 0（假）。对于独立的 MAT 文件程序，请使用 mxIsFromGlobalWS。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/eng_mat` 中的这些示例：

- matcreat.c
- matdgns.c

#### 版本历史

**在 R2006a 之前引入**

### mxIsFromGlobalWS (Fortran)

判断 mxArray 是否从 MATLAB 全局工作区复制而来

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsFromGlobalWS(pm)
mwPointer pm
```

#### 描述

如果数组是从全局工作区复制出来的，该函数返回 1。否则，返回 0。对于独立的 MAT 文件程序，请使用 mxIsFromGlobalWS。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

### mxIsInf (C 和 Fortran)

判断输入是否为无穷大

#### C 语法

```c
#include "matrix.h"
bool mxIsInf(double value);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsInf(value)
real*8 value
```

#### 参数

value
要测试的双精度浮点数

#### 返回值

如果 value 是无穷大，则返回逻辑值 1（真），否则返回逻辑值 0（假）。

#### 描述

调用 mxIsInf 来判断 value 是否等于无穷大或负无穷大。MATLAB 软件将无穷大的值存储在一个名为 Inf 的永久变量中，它代表 IEEE 算术正无穷大。变量 Inf 的值是内置于系统的；你无法修改它。

返回无穷大的操作包括：

- 除以 0。例如，5/0 返回无穷大。
- 导致溢出的操作。例如，exp(10000) 返回无穷大，因为结果太大，无法在你的机器上表示。

如果 value 等于 NaN（非数字），则 mxIsInf 返回 false。换句话说，NaN 不等于无穷大。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxisfinite.c

#### 另请参阅

mxIsFinite, mxIsNaN

#### 版本历史

在 R2006a 之前引入

### mxIsInt16 (C)

判断 mxArray 是否以有符号 16 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsInt16(const mxArray *pm);
```

#### 描述

如果 mxArray 将其真实数据和虚部数据存储为 16 位有符号整数，则 mxIsInt16 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsInt16 等同于调用：

mxGetClassID(pm) == mxINT16_CLASS

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint16

### mxIsInt32 (C)

判断 mxArray 是否以有符号 32 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsInt32(const mxArray *pm);
```

#### 描述

如果 mxArray 将其数据存储为 32 位整数，则 mxIsInt32 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsInt32 等同于调用：

mxGetClassID(pm) == mxINT32_CLASS

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint32

### mxIsInt64 (C)

判断 mxArray 是否以有符号 64 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsInt64(const mxArray *pm);
```

#### 描述

如果 mxArray 将其真实数据和虚部数据表示为 64 位有符号整数，则 mxIsInt64 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsInt64 等同于调用：

mxGetClassID(pm) == mxINT64_CLASS

#### 另请参阅

mxIsClass, mxGetClassID, mxIsUint64

#### 版本历史

在 R2006a 之前引入

### mxIsInt8 (C)

判断 mxArray 是否以有符号 8 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsInt8(const mxArray *pm);
```

#### 描述

使用 mxIsInt8 来判断指定的数组是否将其真实数据和虚部数据表示为 8 位有符号整数。

在 C 中，调用 mxIsInt8 等同于调用：

```c
mxGetClassID(pm) == mxINT8_CLASS
```

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint8

### mxIsInt16 (Fortran)

判断 mxArray 是否以有符号 16 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsInt16(pm)
mwPointer pm
```

#### 描述

如果指定的数组将其真实数据和虚部数据表示为 16 位有符号整数，则 mxIsInt16 返回 1。否则，返回 0。

在 C 中，调用 mxIsInt16 等同于调用：

```c
mxGetClassID(pm) == mxINT16_CLASS
```

在 Fortran 中，调用 mxIsInt16 等同于调用：

```fortran
mxGetClassName(pm) == 'int16'
```

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint16

### mxIsInt32 (Fortran)

判断 mxArray 是否以有符号 32 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsInt32(pm)
mwPointer pm
```

#### 描述

如果 mxArray 将其数据存储为 32 位整数，则 mxIsInt32 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsInt32 等同于调用：

```fortran
mxGetClassName(pm) == 'int32'
```

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint32

### mxIsInt64 (Fortran)

判断 mxArray 是否以有符号 64 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsInt64(pm)
mwPointer pm
```

#### 描述

如果 mxArray 将其数据存储为 64 位有符号整数，则 mxIsInt64 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsInt64 等同于调用：

```fortran
mxGetClassName(pm) == 'int64'
```

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint64

### mxIsInt8 (Fortran)

判断 mxArray 是否以有符号 8 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsInt8(pm)
mwPointer pm
```

#### 描述

如果 mxArray 将其数据存储为 8 位有符号整数，则 mxIsInt8 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsInt8 等同于调用：

```fortran
mxGetClassName(pm) .eq. 'int8'
```

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsUint8

### mxIsLogical (C)

判断 mxArray 是否为 mxLogical 类型

#### C 语法

```c
#include "matrix.h"
bool mxIsLogical(const mxArray *pm);
```

#### 描述

如果 mxArray 中的数据是布尔（逻辑）类型，则 mxIsLogical 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。如果 mxArray 是逻辑类型，则 MATLAB 将所有零视为假，所有非零值视为真。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- mxIsLogical.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass

**主题**
"逻辑（布尔）运算"

### mxIsLogical (Fortran)

判断 mxArray 是否为 mxLogical 类型

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsLogical(pm)
mwPointer pm
```

#### 描述

如果 mxArray 是逻辑类型，则 mxIsLogical 返回 1。否则，返回 0。如果 mxArray 是逻辑类型，则 MATLAB 将所有零视为假，所有非零值视为真。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass

#### 主题

"逻辑（布尔）运算"

### mxIsLogicalScalar (C)

判断标量数组是否为 mxLogical 类型

#### C 语法

```c
#include "matrix.h"
bool mxIsLogicalScalar(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针

#### 返回值

如果 mxArray 是 mxLogical 类且维度为 1x1，则返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

#### 描述

使用 mxIsLogicalScalar 来判断 MATLAB 是将 mxArray 中的标量数据视为逻辑值还是数值。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetScalar | mxGetLogicals | mxIsLogicalScalarTrue | mxIsLogical

#### 主题

"逻辑（布尔）运算"

### mxIsLogicalScalarTrue (C)

判断 mxLogical 类型的标量数组是否为真

#### C 语法

```c
#include "matrix.h"
bool mxIsLogicalScalarTrue(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针

#### 返回值

如果 mxArray 的逻辑标量元素的值为真，则返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

#### 描述

使用 mxIsLogicalScalarTrue 来判断标量 mxArray 的值是真还是假。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetScalar | mxGetLogicals | mxIsLogicalScalar | mxIsLogical

#### 主题

"逻辑（布尔）运算"

### mxIsNaN (C 和 Fortran)

判断输入是否为 NaN（非数字）

#### C 语法

```c
#include "matrix.h"
bool mxIsNaN(double value);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsNaN(value)
real*8 value
```

#### 参数

value
要测试的双精度浮点数

#### 返回值

如果 value 是 NaN（非数字），则返回逻辑值 1（真），否则返回逻辑值 0（假）。

#### 描述

调用 mxIsNaN 来判断 value 是否为 NaN。NaN 是 IEEE 算术中表示非数字的表示形式。NaN 是数学上未定义运算的结果，例如

- 0.0/0.0
- Inf-Inf

系统将一组位模式识别为表示 NaN。NaN 不是单个值；它是一组数字，MATLAB（以及其他符合 IEEE 标准的应用程序）使用它来表示错误条件或缺失数据。

#### 示例

请参阅以下位于 matlabroot/extern/examples/mx 中的示例：

- mxisfinite.c

请参阅以下位于 matlabroot/extern/examples/refbook 中的示例：

- findnz.c
- fulltosparse.c

#### 另请参阅

mxIsFinite, mxIsInf

#### 版本历史

在 R2006a 之前引入

### mxIsNumeric (C)

判断 mxArray 是否为数值型

#### C 语法

```c
#include "matrix.h"
bool mxIsNumeric(const mxArray *pm);
```

#### 描述

调用 mxIsNumeric 来判断指定的数组是否包含数值数据。如果数组的存储类型表示数值数据，则 mxIsNumeric 返回逻辑值 1（真）。调用 mxGetClassID 来确定存储类型。这些类 ID 表示可以包含数值数据的数组的存储类型：

- mxDOUBLE_CLASS
- mxSINGLE_CLASS
- mxINT8_CLASS
- mxUINT8_CLASS
- mxINT16_CLASS
- mxUINT16_CLASS
- mxINT32_CLASS
- mxUINT32_CLASS
- mxINT64_CLASS
- mxUINT64_CLASS

否则，mxIsNumeric 返回逻辑值 0（假）。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 示例

请参阅以下位于 `matlabroot/extern/examples/refbook` 中的示例：

- phonebook.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetClassID

### mxIsNumeric (Fortran)

判断 mxArray 是否为数值型

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsNumeric(pm)
mwPointer pm
```

#### 描述

调用 mxIsNumeric 来判断指定的数组是否包含数值数据。如果数组的存储类型表示数值数据，则 mxIsNumeric 返回 1。调用 mxGetClassID 来确定存储类型。这些类 ID 表示可以包含数值数据的数组的存储类型：

- mxDOUBLE_CLASS
- mxSINGLE_CLASS
- mxINT8_CLASS
- mxUINT8_CLASS
- mxINT16_CLASS
- mxUINT16_CLASS
- mxINT32_CLASS
- mxUINT32_CLASS
- mxINT64_CLASS
- mxUINT64_CLASS

否则，mxIsNumeric 返回 0。

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 示例

请参阅以下位于 *matlabroot*/extern/examples/eng_mat 中的示例：

- matdemo1.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetClassID

### mxIsScalar (C)

判断数组是否为标量数组

#### C 语法

```c
#include "matrix.h"
bool mxIsScalar(const mxArray *array_ptr);
```

#### 参数

array_ptr
    指向 mxArray 的指针

#### 返回值

如果 mxArray 的维度为 1x1，则返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

> 注意 仅对 mxClassID 文档中记录的 mxArray 类使用 mxIsScalar。

#### 示例

请参阅以下位于 *matlabroot*/extern/examples/mx 中的示例：

- mxisscalar.c

#### 版本历史

在 R2015a 中引入

#### 另请参阅

mxGetScalar | mxClassID

### mxIsSingle (C)

判断 mxArray 是否以单精度浮点数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsSingle(const mxArray *pm);
```

#### 描述

如果 mxArray 将其虚部和实部数据存储为单精度浮点数，则 mxIsSingle 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsSingle 等效于调用：

mxGetClassID(pm) == mxSINGLE_CLASS

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 mxArray 数组的指针，指定为 const mxArray*。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID

### mxIsSingle (Fortran)

判断 mxArray 是否以单精度浮点数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsSingle(pm)
mwPointer pm
```

#### 描述

如果 mxArray 将其虚部和实部数据存储为单精度浮点数，则 mxIsSingle 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsSingle 等效于调用：

```fortran
mxGetClassName(pm) .eq. 'single'
```

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxIsClass | mxGetClassID

### mxIsSparse (C)

判断输入是否为稀疏 mxArray

#### C 语法

```c
#include "matrix.h"
bool mxIsSparse(const mxArray *pm);
```

#### 描述

如果 pm 指向稀疏 mxArray，则 mxIsSparse 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。许多例程（例如 mxGetIr 和 mxGetJc）需要稀疏 mxArray 作为输入。

#### 输入参数

pm — MATLAB 数组
const mxArray*

指向 mxArray 数组的指针，指定为 const mxArray*。

#### 示例

请参阅以下位于 *matlabroot*/extern/examples/refbook 中的示例：

- phonebook.c

请参阅以下位于 *matlabroot*/extern/examples/mx 中的示例：

- mxgetnzmax.c
- mxsetdimensions.c
- mxsetnzmax.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxIsClass | mxGetClassID | sparse | mxCreateSparse

### mxIsSparse (Fortran)

判断输入是否为稀疏 mxArray

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsSparse(pm)
mwPointer pm
```

#### 描述

如果 pm 指向稀疏 mxArray，则 mxIsSparse 返回 1。否则，返回 0。许多例程（例如 mxGetIr 和 mxGetJc）需要稀疏 mxArray 作为输入。

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 示例

请参阅以下位于 *matlabroot*/extern/examples/mx 中的示例：

- mxsetdimensionsf.F

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxIsClass | mxGetClassID | sparse | mxCreateSparse

### mxIsStruct (C)

判断 mxArray 是否为结构体

#### C 语法

```c
#include "matrix.h"
bool mxIsStruct(const mxArray *pm);
```

#### 描述

如果 pm 指向结构体 mxArray，则 mxIsStruct 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。许多例程（例如 mxGetFieldNameByNumber 和 mxSetField）需要结构体 mxArray 作为参数。

#### 输入参数

**pm — MATLAB 数组**
const mxArray*

指向 mxArray 数组的指针，指定为 const mxArray*。

#### 示例

请参阅以下位于 *matlabroot*/extern/examples/refbook 中的示例：

- phonebook.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxCreateStructArray

### mxIsStruct (Fortran)

判断 mxArray 是否为结构体

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsStruct(pm)
mwPointer pm
```

#### 描述

如果 pm 指向结构体 mxArray，则 mxIsStruct 返回 1。否则，返回 0。许多例程（例如 mxGetFieldNameByNumber 和 mxSetField）需要结构体 mxArray 作为参数。

#### 输入参数

pm — MATLAB 数组
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxIsClass | mxGetClassID | mxCreateStructArray

### mxIsUint16 (C)

判断 mxArray 是否以无符号 16 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsUint16(const mxArray *pm);
```

#### 说明

如果 mxArray 以 16 位无符号整数存储其数据，则 mxIsUint16 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsUint16 等效于调用：

`mxGetClassID(pm) == mxUINT16_CLASS`

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt16

### mxIsUint32 (C)

判断 mxArray 是否以无符号 32 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsUint32(const mxArray *pm);
```

#### 说明

如果 mxArray 以 32 位无符号整数存储其数据，则 mxIsUint32 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsUint32 等效于调用：

`mxGetClassID(pm) == mxUINT32_CLASS`

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt32

### mxIsUint64 (C)

判断 mxArray 是否以无符号 64 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsUint64(const mxArray *pm);
```

#### 说明

如果 mxArray 以 64 位无符号整数存储其数据，则 mxIsUint64 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsUint64 等效于调用：

`mxGetClassID(pm) == mxUINT64_CLASS`

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt64

### mxIsUint8 (C)

判断 mxArray 是否以无符号 8 位整数表示数据

#### C 语法

```c
#include "matrix.h"
bool mxIsUint8(const mxArray *pm);
```

#### 说明

如果 mxArray 以无符号 8 位整数存储其数据，则 mxIsUint8 返回逻辑值 1（真）。否则，返回逻辑值 0（假）。

在 C 中，调用 mxIsUint8 等效于调用：

`mxGetClassID(pm) == mxUINT8_CLASS`

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsClass` | `mxGetClassID` | `mxIsInt8`

### mxIsUint16 (Fortran)

判断 mxArray 是否以无符号 16 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsUint16(pm)
mwPointer pm
```

#### 返回值

如果 mxArray 以无符号 16 位整数存储其数据，则返回逻辑值 1（真），否则返回逻辑值 0（假）。

#### 说明

如果 mxArray 以 16 位无符号整数存储其数据，则 mxIsUint16 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsUint16 等效于调用：

`mxGetClassName(pm) .eq. 'uint16'`

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt16

### mxIsUint32 (Fortran)

判断 mxArray 是否以无符号 32 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsUint32(pm)
mwPointer pm
```

#### 说明

如果 mxArray 以 32 位无符号整数存储其数据，则 mxIsUint32 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsUint32 等效于调用：

`mxGetClassName(pm) .eq. 'uint32'`

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxIsClass` | `mxGetClassID` | `mxIsInt32`

### mxIsUint64 (Fortran)

判断 mxArray 是否以无符号 64 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsUint64(pm)
mwPointer pm
```

#### 说明

如果 mxArray 以 64 位无符号整数存储其数据，则 mxIsUint64 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsUint64 等效于调用：

`mxGetClassName(pm) .eq. 'uint64'`

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt64

### mxIsUint8 (Fortran)

判断 mxArray 是否以无符号 8 位整数表示数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxIsUint8(pm)
mwPointer pm
```

#### 说明

如果 mxArray 以 8 位无符号整数存储其数据，则 mxIsUint8 返回 1。否则，返回 0。

在 Fortran 中，调用 mxIsUint8 等效于调用：

`mxGetClassName(pm) .eq. 'uint8'`

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 `mwPointer`。

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxIsClass | mxGetClassID | mxIsInt8

### mxLogical (C)

逻辑数组的类型

#### 说明

所有逻辑 mxArray 将其数据元素存储为 `mxLogical` 而不是 `bool`。
包含此类型的头文件是：
`#include "matrix.h"`

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxislogical.c`

#### 另请参阅

`mxCreateLogicalArray`

#### 提示

- 有关 MATLAB 语言脚本和函数中数据的信息，请参阅“数据类型”。

#### 版本历史

**在 R2006a 之前引入**

### mxMakeArrayComplex (C)

将实数 mxArray 转换为复数，保留实数数据

#### C 语法

```c
#include "matrix.h"
int mxMakeArrayComplex(mxArray *pa);
```

#### 说明

使用 mxMakeArrayComplex 将实数 mxArray 转换为复数 mxArray。更新后数组的实部包含原始数组的实数数据。

如果 pa 为空，则该函数返回一个复数空 mxArray。

如果 pa 是复数，则该函数不执行任何操作。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向数值 mxArray 数组的指针。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果失败，则返回 0。如果 pa 为 NULL、非数值或只读，则函数失败。

#### 示例

假设您的应用程序处理复数数据，并且您创建了复数 mxArray 来处理数据。如果将仅包含实数数据的复数数组传递给 MATLAB 函数，则返回值是实数数组。例如，使用以下输入调用 MATLAB sqrt 函数。

```matlab
a = complex([2,4])

a =

   2.0000 + 0.0000i   4.0000 + 0.0000i
```

尽管输入参数是复数，但数据仅为实数，因此函数的输出不再是复数。

```matlab
a1 = sqrt(a)

a1 =

    1.4142    2.0000
```

要保持数据的复数性，请使用 mxMakeArrayComplex 函数包装结果。要构建 MEX 文件 complexFnc.c：

```bash
mex -R2018a complexFnc.c
```

```c
void mexFunction( int nlhs, mxArray *plhs[],
                  int nrhs, const mxArray *prhs[] )
{
    mxArray *rhs[1], *lhs[1];

    /* check for the proper number of arguments */
    if(nrhs != 1) {
        mexErrMsgIdAndTxt("MATLAB:complexFnc:checkrhs","1 input required.");
    }

    if(nlhs > 1) {
        mexErrMsgIdAndTxt("MATLAB:complexFnc:checklhs","Too many output arguments.");
    }

#if MX_HAS_INTERLEAVED_COMPLEX

    /* get the square root */
    rhs[0] = mxDuplicateArray(prhs[0]);
    mexCallMATLAB(1, lhs, 1, rhs, "sqrt");
    if(!mxIsComplex(lhs[0])) {
        /* preserve complexity of data */
        mxMakeArrayComplex(lhs[0]);
    }

    plhs[0] = mxDuplicateArray(lhs[0]);
#endif
}
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxMakeArrayReal

### mxMakeArrayComplex (Fortran)

将实数 mxArray 转换为复数，保留实数数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxMakeArrayComplex(pa)
mwPointer pa
```

#### 说明

使用 mxMakeArrayComplex 将实数 mxArray 转换为复数 mxArray。更新后数组的实部包含原始数组的实数数据。

如果 pa 为空，则该函数返回一个复数空 mxArray。

如果 pa 是复数，则该函数不执行任何操作。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向数值 mxArray 数组的指针。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果失败，则返回 0。如果 pa 为 NULL、非数值或只读，则函数失败。

#### 版本历史

在 R2018b 中引入

#### 另请参阅

`mxMakeArrayReal`

### mxMakeArrayReal (C)

将复数 mxArray 转换为实数，保留实数数据

#### C 语法

```c
#include "matrix.h"
int mxArrayMakeArrayReal(mxArray *pa);
```

#### 描述

使用 `mxArrayMakeArrayReal` 将复数 `mxArray` 转换为实数 `mxArray`。该数组包含来自原始数组实部的数据。如果原始 `mxArray` 是实数，则函数不执行任何操作。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向数值 `mxArray` 数组的指针。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，函数返回 1。

如果失败则返回 0。如果 `pa` 为 NULL、非数值或只读，则函数失败。

#### 示例

假设您的应用程序确定实数是唯一有意义的结果。如果由于数据中的噪声而出现复数结果，则程序会丢弃较小的虚部。但是，如果虚部超过阈值，则程序会抛出错误。

在以下示例 `dropComplexIfUnderThreshold.c` 中，阈值限制设置为 .2。

```c
#include "mex.h"

/* dropComplexIfUnderThreshold 将输入转换为实数双精度标量，
 * 其虚部数据要么不存在，要么小于 LIMIT 的值。
 *
 * 此函数适用于虚部值小于某个可丢弃的 LIMIT 的数据，
 * 然后将结果转换回实数数组。
 *
 * 用法：B = dropComplexIfUnderThreshold(A);
 * 其中：
 *   A 是 mxDOUBLE_CLASS 标量复数或实数。
 *   B 是实数标量，是 A 实数值的副本。
 *
 * 错误情况：
 *   nlhs != 1
 *   nrhs != 1
 *   prhs[0] 不是 mxDOUBLE_CLASS 标量
 *   虚部数据值大于或等于 LIMIT
 *
 * 构建：
 *   mex -R2018a dropComplexIfUnderThreshold.c    - 交错复数 API
 *   mex [-R2017b] dropComplexIfUnderThreshold.c  - 分离复数 API
 *
 * 运行：
 *   >> dropComplexIfUnderThreshold(3)
 *   ans = 3
 *
 *   >> dropComplexIfUnderThreshold(complex(3,.1))
 *   ans = 3
 *
 *   >> dropComplexIfUnderThreshold(complex(1,.2))
 *   Error using dropComplexIfUnderThreshold
 *   Data error.
 *   >>
 */
void mexFunction( int nlhs, mxArray *plhs[],
                  int nrhs, const mxArray *prhs[] )
{
#define LIMIT .2

    /* 检查参数数量是否正确 */
    if(nrhs != 1) {
        mexErrMsgIdAndTxt("MATLAB:dropComplexIfUnderThreshold:checkrhs","需要 1 个输入。");
    }

    if(nlhs > 1) {
        mexErrMsgIdAndTxt("MATLAB:dropComplexIfUnderThreshold:checklhs","输出参数过多。");
    }

    if( !(mxIsDouble(prhs[0]) && mxIsScalar(prhs[0])) ) {
        mexErrMsgIdAndTxt("MATLAB:dropComplexIfUnderThreshold:checkdouble","rhs[0] 必须是双精度标量。");
    }

    plhs[0] = mxDuplicateArray(prhs[0]);

    if(mxIsComplex(prhs[0])) {
#if MX_HAS_INTERLEAVED_COMPLEX
        mxComplexDouble *dt = mxGetComplexDoubles(prhs[0]);

        /* 测试虚部数据是否显著 */
        if( dt[0].imag < LIMIT) {
            mxMakeArrayReal(plhs[0]);
        }
        else {
            mexErrMsgIdAndTxt("MATLAB:dropComplexIfUnderThreshold:outOfBounds","数据错误。");
        }
#else
        mxDouble *dt = mxGetPi(plhs[0]);

        /* 测试虚部数据是否显著 */
        if (dt[0] < LIMIT) {
            mxFree(mxGetPi(plhs[0]));
            mxSetPi(plhs[0], 0);
        } else {
            mexErrMsgIdAndTxt("MATLAB:dropComplexIfUnderThreshold:outOfBounds","数据错误。");
        }
#endif
    }
}
```

要构建 MEX 文件，请输入：

```
mex -R2018a dropComplexIfUnderThreshold.c
```

要测试该函数，请输入：

```
dropComplexIfUnderThreshold(3)

ans = 3

dropComplexIfUnderThreshold(complex(3,.1))

ans = 3

dropComplexIfUnderThreshold(complex(1,.2))

Error using dropComplexIfUnderThreshold
Data error.
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxMakeArrayComplex

### mxMakeArrayReal (Fortran)

将复数 `mxArray` 转换为实数，保留实数数据

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxMakeArrayReal(pa)
mwPointer pa
```

#### 描述

使用 `mxMakeArrayReal` 将复数 `mxArray` 转换为实数 `mxArray`。该数组包含来自原始数组实部的数据。如果原始 `mxArray` 是实数，则函数不执行任何操作。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向数值 `mxArray` 数组的指针。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，函数返回 1。

如果失败则返回 0。如果 `pa` 为 NULL、非数值或只读，则函数失败。

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxMakeArrayComplex

### mxMalloc (C 和 Fortran)

使用 MATLAB 内存管理器分配未初始化的动态内存

#### C 语法

```c
#include "matrix.h"
#include <stdlib.h>
void *mxMalloc(mwSize n);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxMalloc(n)
mwSize n
```

#### 参数

n
要分配的字节数，n 必须大于 0

#### 返回值

如果成功，返回指向已分配动态内存起始位置的指针。如果在 MAT 或引擎独立应用程序中失败，则 mxMalloc 在 C 中返回 NULL（在 Fortran 中返回 0）。如果在 MEX 文件中失败，则 MEX 文件终止，控制权返回给 MATLAB 提示符。

当可用堆空间不足时，mxMalloc 失败。

如果在 C 中以值 n = 0 调用 mxMalloc，则 MATLAB 返回 NULL 或有效指针。

#### 描述

mxMalloc 分配足以容纳 n 字节的连续堆空间。要在 MATLAB 应用程序中分配内存，请使用 mxMalloc 而不是 ANSI C 的 malloc 函数。

在 MEX 文件中（但不在 MAT 或引擎应用程序中），mxMalloc 将分配的内存注册到 MATLAB 内存管理器。当控制权返回给 MATLAB 提示符时，内存管理器会自动释放（或取消分配）此内存。

如何管理此函数创建的内存取决于分配给它的数据的用途。如果您使用 mxSetDoubles 等函数将其分配给 plhs[] 中的输出参数，则 MATLAB 负责释放内存。

如果您在内部使用数据，则 MATLAB 内存管理器维护一个由该函数分配的所有内存的列表，并在控制权返回给 MATLAB 提示符时自动释放（取消分配）内存。通常，我们建议 MEX 文件函数销毁自己的临时数组并释放自己动态分配的内存。在源 MEX 文件中执行此清理比依赖自动机制更有效。因此，当您完成使用此函数分配的内存时，请调用 mxFree 来取消分配内存。

如果您未将此数据分配给输出参数，并且希望它在 MEX 文件完成后仍然存在，则请在调用此函数后调用 `mexMakeMemoryPersistent`。如果您编写具有持久内存的 MEX 文件，请务必注册一个 `mexAtExit` 函数，以便在 MEX 文件被清除时释放分配的内存。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxmalloc.c`
- `mxsetdimensions.c`

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `arrayFillSetPr.c`

#### 另请参阅

`mexAtExit`, `mexMakeArrayPersistent`, `mexMakeMemoryPersistent`, `mxCalloc`, `mxDestroyArray`, `mxFree`, `mxRealloc`

#### 版本历史

在 R2006a 之前引入

### mxRealloc (C 和 Fortran)

使用 MATLAB 内存管理器重新分配动态内存

#### C 语法

```c
#include "matrix.h"
#include <stdlib.h>
void *mxRealloc(void *ptr, mwSize size);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxRealloc(ptr, size)
mwPointer ptr
mwSize size
```

#### 参数

ptr
    指向由 mxCalloc、mxMalloc 或 mxRealloc 分配的内存块的指针。
size
    已分配内存的新大小（以字节为单位）。

#### 返回值

如果成功，返回指向重新分配的内存块起始位置的指针。如果在 MAT 或引擎独立应用程序中失败，则 mxRealloc 在 C 中返回 NULL（在 Fortran 中返回 0），并且原始内存块保持不变。（使用 mxFree 释放原始内存块）。如果在 MEX 文件中失败，则 MEX 文件终止，控制权返回给 MATLAB 提示符。

当可用堆空间不足时，mxRealloc 失败。

#### 描述

mxRealloc 更改已使用 mxCalloc、mxMalloc 或 mxRealloc 分配的内存块的大小。要在 MATLAB 应用程序中分配内存，请使用 mxRealloc 而不是 ANSI C 的 realloc 函数。

mxRealloc 将 ptr 指向的内存块的大小更改为 size 字节。重新分配的内存的内容在新旧大小中较小者之前保持不变。重新分配的内存可能位于与原始内存不同的位置，因此返回的指针可能与 ptr 不同。如果内存位置发生变化，则 mxRealloc 释放 ptr 指向的原始内存块。

如果 size 大于 0 且在 C 中 ptr 为 NULL（在 Fortran 中为 0），则 mxRealloc 的行为类似于 mxMalloc。mxRealloc 分配一个大小为 size 字节的新内存块，并返回指向新块的指针。

## mxRealloc（C 和 Fortran）

分配或重新分配动态内存

#### C 语法

```c
#include "matrix.h"
void *mxRealloc(void *ptr, size_t size);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer function mxRealloc(ptr, size)
mwPointer ptr
mwPointer size
```

#### 参数

`ptr`
    指向要重新分配的内存块的指针。

`size`
    要分配的字节数。

#### 描述

调用 `mxRealloc` 来分配或重新分配一个大小为 `size` 字节的内存块。如果 `size` 为 0 且在 C 中 `ptr` 不为 `NULL`（在 Fortran 中为 0），则 `mxRealloc` 会释放 `ptr` 指向的内存，并在 C 中返回 `NULL`（在 Fortran 中返回 0）。

在 MEX 文件中（但不适用于 MAT 或引擎应用程序），`mxRealloc` 会将分配的内存注册到 MATLAB 内存管理器。当控制权返回到 MATLAB 命令行时，内存管理器会自动释放（或解除分配）此内存。

你如何管理此函数创建的内存取决于分配给它的数据的用途。如果你使用 `mxSetDoubles` 等函数将其分配给 `plhs[]` 中的输出参数，则由 MATLAB 负责释放内存。

如果你在内部使用数据，则 MATLAB 内存管理器会维护一个由该函数分配的所有内存的列表，并在控制权返回到 MATLAB 命令行时自动释放（解除分配）内存。通常，我们建议 MEX 文件函数销毁自己的临时数组并释放自己动态分配的内存。在源 MEX 文件中执行此清理比依赖自动机制更高效。因此，当你使用完此函数分配的内存后，请调用 `mxFree` 来解除分配内存。

如果你不将此数据分配给输出参数，并且希望它在 MEX 文件完成后仍然存在，那么请在调用此函数后调用 `mexMakeMemoryPersistent`。如果你编写了一个具有持久内存的 MEX 文件，请务必注册一个 `mexAtExit` 函数，以便在 MEX 文件被清除时释放分配的内存。

#### 示例

参见 `matlabroot/extern/examples/mx` 中的这些示例：

- `mxsetnzmax.c`

#### 另请参阅

`mexAtExit`, `mexMakeArrayPersistent`, `mexMakeMemoryPersistent`, `mxCalloc`, `mxDestroyArray`, `mxFree`, `mxMalloc`

#### 版本历史

**在 R2006a 之前引入**

### mxRemoveField（C 和 Fortran）

从结构体数组中移除字段

#### C 语法

```c
#include "matrix.h"
void mxRemoveField(mxArray *pm, int fieldnumber);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxRemoveField(pm, fieldnumber)
mwPointer pm
integer*4 fieldnumber
```

#### 参数

`pm`
    指向结构体 mxArray 的指针。

`fieldnumber`
    你要移除的字段的编号。在 C 中，要移除第一个字段，请将 fieldnumber 设置为 0；要移除第二个字段，请将 fieldnumber 设置为 1；依此类推。在 Fortran 中，要移除第一个字段，请将 fieldnumber 设置为 1；要移除第二个字段，请将 fieldnumber 设置为 2；依此类推。

#### 描述

调用 `mxRemoveField` 从结构体数组中移除一个字段。如果该字段不存在，则不会发生任何事情。此函数不会销毁字段值。要销毁实际的字段值，请调用 `mxRemoveField`，然后调用 `mxDestroyArray`。

考虑一个初始化为以下内容的 MATLAB 结构体：

```matlab
patient.name = 'John Doe';
patient.billing = 127.00;
patient.test = [79 75 73; 180 178 177.5; 220 210 205];
```

在 C 中，字段编号 0 代表字段 name；字段编号 1 代表字段 billing；字段编号 2 代表字段 test。在 Fortran 中，字段编号 1 代表字段 name；字段编号 2 代表字段 billing；字段编号 3 代表字段 test。

#### 另请参阅

`mxAddField`, `mxDestroyArray`, `mxGetFieldByNumber`

#### 版本历史

**在 R2006a 之前引入**

### mxSetCell（C 和 Fortran）

设置元胞数组的内容

#### C 语法

```c
#include "matrix.h"
void mxSetCell(mxArray *pm, mwIndex index, mxArray *value);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetCell(pm, index, value)
mwPointer pm, value
mwIndex index
```

#### 参数

`pm`
    指向元胞 mxArray 的指针。

`index`
    从 mxArray 开头算起的索引。指定第一个元胞与你要设置的元胞之间的元素数量。在多维元胞数组中计算索引最简单的方法是调用 `mxCalcSingleSubscript`。

`value`
    指向元胞新值的指针。你可以将任何类型的 mxArray 放入元胞中。你甚至可以将另一个元胞 mxArray 放入元胞中。

#### 描述

调用 `mxSetCell` 将指定的值放入元胞 mxArray 的特定元胞中。

> **注意** MEX 文件的输入是只读的常量 mxArray。不要修改输入。使用 `mxSetCell*` 或 `mxSetField*` 函数修改 MATLAB 参数的元胞或字段会导致不可预测的结果。

此函数不会释放为被其替换的现有数据分配的任何内存。要释放现有内存，请在调用 `mxSetCell` 之前，对 `mxGetCell` 返回的指针调用 `mxDestroyArray`。

#### 示例

参见 `matlabroot/extern/examples/refbook` 中的这些示例：

- `phonebook.c`

参见 `matlabroot/extern/examples/mx` 中的这些示例：

- `mxcreatecellmatrix.c`
- `mxcreatecellmatrixf.F`

#### 另请参阅

`mxCreateCellArray`, `mxCreateCellMatrix`, `mxGetCell`, `mxIsCell`, `mxDestroyArray`

#### 版本历史

**在 R2006a 之前引入**

### mxSetClassName（C）

将结构体数组转换为 MATLAB 对象数组

> **注意** 对于未使用 `classdef` 语句定义的类，请使用 `mxSetClassName`。

#### C 语法

```c
#include "matrix.h"
int mxSetClassName(mxArray *array_ptr, const char *classname);
```

#### 参数

`array_ptr`
    指向 `mxSTRUCT_CLASS` 类的 `mxArray` 的指针。

`classname`
    要将 `array_ptr` 转换到的对象类。

#### 返回值

成功返回 0，否则返回非零值。失败的一个原因是 `array_ptr` 不是结构体 `mxArray`。调用 `mxIsStruct` 来确定 `array_ptr` 是否是结构体。

#### 描述

`mxSetClassName` 将结构体数组转换为对象数组，以便稍后保存到 MAT 文件中。MATLAB 在通过 `LOAD` 命令加载对象之前不会注册或验证该对象。如果指定的 `classname` 是 MATLAB 中未定义的类，则 `LOAD` 会将对象转换回简单的结构体数组。

#### 另请参阅

`mxIsClass`, `mxGetClassID`, `mxIsStruct`

#### 版本历史

**在 R2006a 之前引入**

### mxSetData（C）

设置指向非数值 mxArray 中数据元素的指针

> **注意** 不建议对数值数组使用 `mxSetData`。请改用类型化的数据访问函数。有关更多信息，请参见“兼容性注意事项”。

#### C 语法

```c
#include "matrix.h"
void mxSetData(mxArray *pm, void *pa);
```

#### 描述

仅对非数值数组使用 `mxSetData` 来设置数据元素。

对于数值数组，MathWorks 建议你创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参见：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”
- 示例 `arrayFillSetData.c`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

`mxSetData` 函数不会释放为现有数据分配的内存。要释放现有内存，请对 `mxGetData` 返回的指针调用 `mxFree`。

#### 输入参数

**pm — 指向非数值 MATLAB 数组的指针**
`mxArray *`

指向非数值 MATLAB 数组的指针，指定为 `mxArray *`。

**pa — 指向数据数组的指针**
`void *`

指向 mxArray 内数据数组的指针，指定为 `void *`。

该数组必须位于动态内存中。调用 `mxMalloc` 来分配此内存。不要使用 ANSI C 的 `calloc` 函数，因为它可能导致内存对齐问题，从而导致程序终止。

#### 版本历史

**在 R2006a 之前引入**

##### R2018a：mxSetData 的结果因构建选项而异

行为在 R2018a 中发生了变化

对于复数数值 mxArray，`mxSetData` 函数根据 mex 构建选项设置不同的值。

如果你使用默认的特定于发行版的选项（`-R2017b`）构建 MEX 文件，则该函数将数组的元素设置为仅实数值。

如果你使用 `-R2018a` 选项构建 MEX 文件，则：

- 当 `pm` 是实数数组时，`pa` 成为 `pm` 的实部。
- 当 `pm` 是复数数组时，`pa` 也必须是复数。否则，`pa` 的元素将成为交错的实部和虚部值，而不是仅实数值。

#### 另请参阅

**主题**

- `arrayFillSetData.c`
- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxSetData (Fortran)

设置非数值 mxArray 中数据元素的指针

> **注意** 不建议对数值数组使用 mxSetData。请改用类型化的数据访问函数。更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetData(pm, pr)
mwPointer pm, pr
```

#### 描述

仅对非数值数组使用 mxSetData 来设置数据元素。

对于数值数组，MathWorks 建议你创建 MEX 文件，并更新现有的 MEX 文件以使用交错复数 API 中的类型化数据访问函数。更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”

要构建 MEX 文件，请使用 `-R2018a` 选项调用 mex。

mxSetData 函数不会释放为现有数据分配的内存。要释放现有内存，请对 mxGetData 返回的指针调用 mxFree。

#### 输入参数

**pm — 指向非数值 MATLAB 数组的指针**
`mwPointer`

指向非数值 MATLAB 数组的指针，指定为 mwPointer。

**pa — 指向数据数组的指针**
`mwPointer`

指向 mxArray 内数据数组的指针，指定为 mwPointer。

该数组必须位于动态内存中。请调用 mxMalloc 来分配此内存。

#### 版本历史记录

**在 R2006a 之前引入**

**R2018b：mxSetData 的结果因构建选项而异**
*行为在 R2018b 中发生更改*

对于复数数值 `mxArray`，`mxSetData` 函数根据 mex 构建选项设置不同的值。

如果你使用默认的特定于发行版的选项（`-R2017b`）构建 MEX 文件，则该函数将数组的元素设置为仅实数值。

如果你使用 `-R2018a` 选项构建 MEX 文件，则：

- 当 `pm` 是实数数组时，`pa` 成为 `pm` 的实部。
- 当 `pm` 是复数数组时，`pa` 也必须是复数。否则，`pa` 的元素将成为交错的实部和虚部值，而不是仅实数值。

#### 另请参阅

**主题**
“C MEX 文件中的类型化数据访问”
“MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxSetDimensions (C)

修改维度数量和每个维度的大小

#### C 语法

```
#include "matrix.h"
int mxSetDimensions(mxArray *pm, const mwSize *dims, mwSize ndim);
```

#### 描述

mxSetDimensions 成功时返回 0，失败时返回 1。mxSetDimensions 分配堆空间以保存输入的大小数组。因此，增加维度数量可能导致系统堆空间耗尽（尽管可能性不大）。

调用 mxSetDimensions 来重塑现有的 mxArray。mxSetDimensions 类似于 mxSetM 和 mxSetN；但是，mxSetDimensions 为重塑具有两个以上维度的 mxArray 提供了更大的控制。

mxSetDimensions 不会为 pr 或 pi 数组分配或释放任何空间。因此，如果你的 mxSetDimensions 调用增加了 mxArray 中的元素数量，则应相应地扩大 pr（以及 pi，如果存在）数组。

如果你的 mxSetDimensions 调用减少了 mxArray 中的元素数量，则可以选择使用 mxRealloc 减小 pr 和 pi 数组的大小。

MATLAB 会自动删除 dims 参数中指定的任何尾随单例维度。例如，如果 ndim 等于 5 且 dims 等于 [4 1 7 1 1]，则结果数组的维度为 4-by-1-by-7。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

**dims — 维度数组**
`mwSize`

维度数组。维度数组中的每个元素包含该维度中数组的大小，指定为 `mwSize`。例如，在 Fortran 中，将 `dims(1)` 设置为 5，将 `dims(2)` 设置为 7，将建立一个 5-by-7 的 mxArray。在大多数情况下，`dims` 数组中有 `ndim` 个元素。

**ndim — 维度数量**
`mwSize`

维度数量，指定为 `mwSize`。

#### 示例

请参阅 *matlabroot*/extern/examples/mx 中的以下示例：

- mxsetdimensions.c

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

mxGetNumberOfDimensions | mxSetM | mxSetN | mxRealloc

### mxSetDimensions (Fortran)

修改维度数量和每个维度的大小

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetDimensions(pm, dims, ndim)
mwPointer pm
mwSize ndim
mwSize dims(ndim)
```

#### 描述

mxSetDimensions 成功时返回 0，失败时返回 1。mxSetDimensions 分配堆空间以保存输入的大小数组。因此，增加维度数量可能导致系统堆空间耗尽（尽管可能性不大）。

调用 mxSetDimensions 来重塑现有的 mxArray。mxSetDimensions 类似于 mxSetM 和 mxSetN；但是，mxSetDimensions 为重塑具有两个以上维度的 mxArray 提供了更大的控制。

mxSetDimensions 不会为 pr 或 pi 数组分配或释放任何空间。因此，如果你的 mxSetDimensions 调用增加了 mxArray 中的元素数量，则应相应地扩大 pr（以及 pi，如果存在）数组。

如果你的 mxSetDimensions 调用减少了 mxArray 中的元素数量，则可以选择使用 mxRealloc 减小 pr 和 pi 数组的大小。

MATLAB 会自动删除 dims 参数中指定的任何尾随单例维度。例如，如果 ndim 等于 5 且 dims 等于 [4 1 7 1 1]，则结果数组的维度为 4-by-1-by-7。

#### 输入参数

**pm — MATLAB 数组**
mwPointer

指向 mxArray 数组的指针，指定为 mwPointer。

**dims — 维度数组**
mwSize

维度数组。维度数组中的每个元素包含该维度中数组的大小，指定为 mwSize。例如，在 Fortran 中，将 dims(1) 设置为 5，将 dims(2) 设置为 7，将建立一个 5-by-7 的 mxArray。在大多数情况下，dims 数组中有 ndim 个元素。

**ndim — 维度数量**
mwSize

维度数量，指定为 mwSize。

#### 示例

请参阅 `matlabroot`/extern/examples/mx 中的以下示例：

- mxsetdimensionsf.F

#### 版本历史记录

在 R2006a 之前引入

#### 另请参阅

mxGetNumberOfDimensions | mxSetM | mxSetN | mxRealloc

### mxSetField (C 和 Fortran)

根据索引和字段名设置结构数组中的字段值

#### C 语法

```
#include "matrix.h"
void mxSetField(mxArray *pm, mwIndex index,
    const char *fieldname, mxArray *pvalue);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetField(pm, index, fieldname, pvalue)
mwPointer pm, pvalue
mwIndex index
character*(*) fieldname
```

#### 参数

pm
    指向结构 mxArray 的指针。调用 mxIsStruct 以确定 pm 是否指向结构 mxArray。

index
    数组中元素的索引。

    在 C 中，mxArray 的第一个元素的索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素的索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

    有关计算索引的详细信息，请参阅 mxCalcSingleSubscript。

fieldname
    结构中字段的名称。该字段必须存在于结构中。调用 mxGetFieldNameByNumber 或 mxGetFieldNumber 以确定现有的字段名。

pvalue
    指向包含要分配给 fieldname 的数据的 mxArray 的指针。

#### 描述

使用 mxSetField 将 pvalue 的内容分配给元素索引的字段 fieldname。

如果你想替换 fieldname 的内容，请首先释放现有数据的内存。使用 mxGetField 函数获取指向该字段的指针，对该指针调用 mxDestroyArray，然后调用 mxSetField 分配新值。

你不能将 pvalue 分配给结构中的多个字段或 mxArray 中的多个元素。如果你想将 pvalue 的内容分配给多个字段，请使用 mxDuplicateArray 函数制作数据的副本，然后对每个副本调用 mxSetField。

要释放使用此函数创建的结构的内存，仅对结构数组调用 `mxDestroyArray`。不要对 `pvalue` 指向的数组调用 `mxDestroyArray`。如果你这样做，MATLAB 会尝试两次释放相同的内存，这可能会损坏内存。

> **注意** MEX 文件的输入是常量只读 mxArrays。不要修改输入。使用 `mxSetCell*` 或 `mxSetField*` 函数修改 MATLAB 参数的单元格或字段会导致不可预测的结果。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxcreatestructarray.c`

#### 另请参阅

`mxCreateStructArray`, `mxCreateStructMatrix`, `mxGetField`, `mxGetFieldNameByNumber`, `mxGetFieldNumber`, `mxGetNumberOfFields`, `mxIsStruct`, `mxSetFieldByNumber`, `mxDestroyArray`, `mxCalcSingleSubscript`

#### 替代方法

##### C 语言

在 C 中，你可以将以下语句：

```
field_num = mxGetFieldNumber(pa, "fieldname");
mxSetFieldByNumber(pa, index, field_num, new_value_pa);
```

替换为对 `mxSetField` 的调用：

```
mxSetField(pa, index, "fieldname", new_value_pa);
```

##### Fortran 语言

在 Fortran 中，你可以将以下语句：

```
fieldnum = mxGetFieldNumber(pm, 'fieldname')
mxSetFieldByNumber(pm, index, fieldnum, newvalue)
```

替换为对 `mxSetField` 的调用：

```
mxSetField(pm, index, 'fieldname', newvalue)
```

#### 版本历史记录

**在 R2006a 之前引入**

### mxSetFieldByNumber（C 和 Fortran）

在结构体数组中设置字段值，给定索引和字段号

#### C 语法

```
#include "matrix.h"
void mxSetFieldByNumber(mxArray *pm, mwIndex index,
    int fieldnumber, mxArray *pvalue);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetFieldByNumber(pm, index, fieldnumber, pvalue)
mwPointer pm, pvalue
mwIndex index
integer*4 fieldnumber
```

#### 参数

pm
    指向结构体 mxArray 的指针。调用 mxIsStruct 以确定 pm 是否指向结构体 mxArray。

index
    所需元素的索引。

    在 C 中，mxArray 的第一个元素索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

    有关计算索引的详细信息，请参阅 mxCalcSingleSubscript。

fieldnumber
    字段在结构体中的位置。该字段必须存在于结构体中。

    在 C 中，每个元素中的第一个字段的 fieldnumber 为 0。最后一个字段的 fieldnumber 为 N-1，其中 N 是字段的数量。

    在 Fortran 中，每个元素中的第一个字段的 fieldnumber 为 1。最后一个字段的 fieldnumber 为 N，其中 N 是字段的数量。

pvalue
    指向包含要分配的数据的 mxArray 的指针。

#### 描述

使用 mxSetFieldByNumber 将 pvalue 的内容分配给元素索引中由 fieldnumber 指定的字段。mxSetFieldByNumber 类似于 mxSetField；但是，该函数通过位置号而不是名称来标识字段。

如果你想替换 `fieldnumber` 处的内容，请先释放现有数据的内存。使用 `mxGetFieldByNumber` 函数获取指向该字段的指针，对该指针调用 `mxDestroyArray`，然后调用 `mxSetFieldByNumber` 分配新值。

你不能将 `pvalue` 分配给结构体中的多个字段或 `mxArray` 中的多个元素。如果你想将 `pvalue` 的内容分配给多个字段，请使用 `mxDuplicateArray` 函数制作数据的副本，然后对每个副本调用 `mxSetFieldByNumber`。

要释放使用此函数创建的结构体的内存，只需对结构体数组调用 `mxDestroyArray`。不要对数组 `pvalue` 指向的数组调用 `mxDestroyArray`。如果你这样做，MATLAB 会尝试两次释放相同的内存，这可能会损坏内存。

> **注意** MEX 文件的输入是常量只读 mxArrays。不要修改输入。使用 `mxSetCell*` 或 `mxSetField*` 函数修改 MATLAB 参数的单元格或字段会导致不可预测的结果。

#### 替代方法

##### C 语言

在 C 中，调用：

`mxSetField(pa, index, "field_name", new_value_pa);`

等同于调用：

`field_num = mxGetFieldNumber(pa, "field_name");`
`mxSetFieldByNumber(pa, index, field_num, new_value_pa);`

##### Fortran 语言

在 Fortran 中，调用：

`mxSetField(pm, index, 'fieldname', newvalue)`

等同于调用：

`fieldnum = mxGetFieldNumber(pm, 'fieldname')`
`mxSetFieldByNumber(pm, index, fieldnum, newvalue)`

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的这些示例：

- `mxcreatestructarray.c`

#### 另请参阅

`mxCreateStructArray`, `mxCreateStructMatrix`, `mxGetFieldByNumber`, `mxGetFieldNameByNumber`, `mxGetFieldNumber`, `mxGetNumberOfFields`, `mxIsStruct`, `mxSetField`, `mxDestroyArray`, `mxCalcSingleSubscript`

#### 版本历史

在 R2006a 之前引入

### mxSetImagData（C）

在数值 mxArray 中设置虚部数据元素

> **注意** `mxSetImagData` 在交错复数 API 中不可用。请改用类型化数据访问函数。有关更多信息，请参阅“兼容性注意事项”。

#### C 语法

```
#include "matrix.h"
void mxSetImagData(mxArray *pm, void *pi);
```

#### 描述

`mxSetImagData` 函数类似于 `mxSetPi`，不同之处在于在 C 中，其 `pi` 参数是 `void *`。在内容不是 `double` 的数值数组上使用此函数。

`mxSetImagData` 函数不会释放为现有数据分配的内存。要释放现有内存，请对 `mxGetImagData` 返回的指针调用 `mxFree`。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
`mxArray*`

指向 MATLAB 数组的指针，指定为 `mxArray *`。

**pi — 指向复数数据数组的指针**
`void*`

指向 `mxArray` 内复数数据数组的指针，指定为 `void *`。数组中的每个元素包含一个值的虚部。

数组必须位于动态内存中。调用 `mxCalloc` 分配此内存。不要使用 ANSI C 的 `calloc` 函数，它可能导致内存对齐问题，从而导致程序终止。如果 `pi` 指向静态内存，则在销毁数组时会导致内存错误。

#### 版本历史

**在 R2006a 之前引入**

**R2018a：不要使用独立复数 API**
*从 R2018a 开始不推荐使用*

MathWorks 建议你创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。这些函数会验证输入数组是否为复数且类型是否正确。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018a：使用交错复数 API 构建 mxSetImagData 时出错

*从 R2018a 开始出错*

`mxSetImagData` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2017b myMexFile.c
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

#### 主题

“C MEX 文件中的类型化数据访问”
“MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxSetImagData（Fortran）

在数值 mxArray 中设置虚部数据元素

> **注意** mxSetImagData 在交错复数 API 中不可用。请改用类型化数据访问函数。有关更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetImagData(pm, pi)
mwPointer pm, pi
```

#### 描述

mxSetImagData 函数类似于 mxSetPi。在内容不是 double 的数值数组上使用此函数。

mxSetImagData 函数不会释放为现有数据分配的内存。要释放现有内存，请对 mxGetImagData 返回的指针调用 mxFree。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mwPointer

指向 MATLAB 数组的指针，指定为 mwPointer。

**pi — 指向复数数据数组的指针**
mwPointer

指向 mxArray 内复数数据数组的指针，指定为 mwPointer。数组中的每个元素包含一个值的虚部。

数组必须位于动态内存中；调用 mxMalloc 分配此内存。如果 pi 指向静态内存，则在销毁数组时会导致内存错误。

#### 版本历史

**在 R2006a 之前引入**

**R2018b：不要使用独立复数 API**
*从 R2018b 开始不推荐使用*

MathWorks 建议你创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。这些函数会验证输入数组是否为复数且类型是否正确。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MATLAB 对 MEX 函数中交错复数 API 的支持”
- “升级 MEX 文件以使用交错复数 API”

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018b：使用交错复数 API 构建 `mxSetImagData` 时出错

*从 R2018b 开始出错*

`mxSetImagData` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2017b myMexFile.F
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

#### 主题

“C MEX 文件中的类型化数据访问”
“MATLAB 对 MEX 函数中交错复数 API 的支持”

### mxSetIr（C 和 Fortran）

稀疏数组的 IR 数组

#### C 语法

```c
#include "matrix.h"
void mxSetIr(mxArray *pm, mwIndex *ir);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetIr(pm, ir)
mwPointer pm, ir
```

#### 参数

- `pm`：指向稀疏 `mxArray` 的指针
- `ir`：指向 `ir` 数组的指针。`ir` 数组必须按列优先顺序排序。

#### 描述

使用 `mxSetIr` 来指定稀疏 `mxArray` 的 `ir` 数组。`ir` 数组是一个整数数组；其长度等于为稀疏数组分配的存储空间 `nzmax`，或非零矩阵元素的数量 `nnz`。

`ir` 数组中的每个元素表示一个非零元素所在的行（偏移量为 1）。（`jc` 数组是一个索引，它间接指定了非零元素所在的列。有关 `jc` 的更多详细信息，请参阅 `mxSetJc`。）

例如，假设你通过输入以下命令创建了一个名为 `Sparrow` 的 7x3 稀疏 `mxArray`，其中包含六个非零元素：

```matlab
Sparrow = zeros(7,3);
Sparrow(2,1) = 1;
Sparrow(5,1) = 1;
Sparrow(3,2) = 1;
Sparrow(2,3) = 2;
Sparrow(5,3) = 1;
Sparrow(6,3) = 1;
Sparrow = sparse(Sparrow);
```

`pr` 数组存储稀疏矩阵的实数数据，在 `Sparrow` 中是五个 1 和一个 2。如果存在任何非零虚部数据，则存储在 `pi` 数组中。

| 下标 | ir | pr | jc | 注释 |
| :--- | :--- | :--- | :--- | :--- |
| (2,1) | 1 | 1 | 0 | 第 1 列；ir 为 1，因为行是 2。 |
| (5,1) | 4 | 1 | 2 | 第 1 列；ir 为 4，因为行是 5。 |
| (3,2) | 2 | 1 | 3 | 第 2 列；ir 为 2，因为行是 3。 |
| (2,3) | 1 | 2 | 6 | 第 3 列；ir 为 1，因为行是 2。 |
| (5,3) | 4 | 1 | | 第 3 列；ir 为 4，因为行是 5。 |
| (6,3) | 5 | 1 | | 第 3 列；ir 为 5，因为行是 6。 |

请注意，`ir` 数组中的每个元素总是比相应非零元素的行号小 1。例如，第一个非零元素在第 2 行；因此，`ir` 中的第一个元素是 1（即 2 – 1）。第二个非零元素在第 5 行；因此，`ir` 中的第二个元素是 4（5 – 1）。

`ir` 数组必须按列优先顺序排列。`ir` 数组必须首先定义第 1 列（如果有）的行位置，然后是第 2 列（如果有）的行位置，依此类推，直到第 N 列。在每一列内，行位置 1 必须出现在行位置 2 之前，依此类推。

`mxSetIr` 不会为你排序 `ir` 数组；你必须指定一个已经排序的 `ir` 数组。

此函数不会释放它所替换的现有数据分配的任何内存。要释放现有内存，请在调用 `mxSetIr` 之前，对 `mxGetIr` 返回的指针调用 `mxFree`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxsetnzmax.c`

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- `explore.c`

#### 另请参阅

`mxCreateSparse`、`mxGetIr`、`mxGetJc`、`mxSetJc`、`mxFree`、`nzmax`、`nnz`

#### 版本历史

在 R2006a 之前引入

### mxSetJc（C 和 Fortran）

稀疏数组的 JC 数组

#### C 语法

```c
#include "matrix.h"
void mxSetJc(mxArray *pm, mwIndex *jc);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetJc(pm, jc)
mwPointer pm, jc
```

#### 参数

- `pm`：指向稀疏 `mxArray` 的指针
- `jc`：指向 `jc` 数组的指针

#### 描述

使用 `mxSetJc` 为稀疏 `mxArray` 指定一个新的 `jc` 数组。`jc` 数组是一个具有 n+1 个元素的整数数组，其中 n 是稀疏 `mxArray` 的列数。

如果稀疏 `mxArray` 的第 j 列有任何非零元素，则：

- `jc[j]` 是 `ir`、`pr` 和 `pi`（如果存在）中第 j 列第一个非零元素的索引。
- `jc[j+1]-1` 是第 j 列最后一个非零元素的索引。
- 对于稀疏矩阵的第 j 列，`jc[j]` 是所有前面列中非零元素的总数。

稀疏 `mxArray` 第 j 列的非零元素数量为：

`jc[j+1] - jc[j];`

对于稀疏 `mxArray` 的第 j 列，`jc[j]` 是所有前面列中非零元素的总数。`jc` 数组的最后一个元素 `jc[列数]` 等于 `nnz`，即整个稀疏 `mxArray` 中非零元素的数量。

例如，考虑一个名为 `Sparrow` 的 7x3 稀疏 `mxArray`，其中包含六个非零元素，通过输入以下命令创建：

```matlab
Sparrow = zeros(7,3);
Sparrow(2,1) = 1;
Sparrow(5,1) = 1;
Sparrow(3,2) = 1;
Sparrow(2,3) = 2;
Sparrow(5,3) = 1;
Sparrow(6,3) = 1;
Sparrow = sparse(Sparrow);
```

下表列出了 `ir`、`jc` 和 `pr` 数组的内容。

| 下标 | ir | pr | jc | 注释 |
| :--- | :--- | :--- | :--- | :--- |
| (2,1) | 1 | 1 | 0 | 第 1 列包含两个非零元素，行由 `ir[0]` 和 `ir[1]` 指定 |
| (5,1) | 4 | 1 | 2 | 第 2 列包含一个非零元素，行由 `ir[2]` 指定 |
| (3,2) | 2 | 1 | 3 | 第 3 列包含三个非零元素，行由 `ir[3]`、`ir[4]` 和 `ir[5]` 指定 |
| (2,3) | 1 | 2 | 6 | 总共有六个非零元素。 |
| (5,3) | 4 | 1 | | |
| (6,3) | 5 | 1 | | |

作为一个更稀疏的 `mxArray` 的例子，考虑一个名为 `Spacious` 的 1000x8 稀疏 `mxArray`，其中仅包含三个非零元素。`ir`、`pr` 和 `jc` 数组包含此表中列出的值。

| 下标 | ir | pr | jc | 注释 |
| :--- | :--- | :--- | :--- | :--- |
| (73,2) | 72 | 1 | 0 | 第 1 列不包含非零元素。 |
| (50,3) | 49 | 1 | 0 | 第 2 列包含一个非零元素，行由 `ir[0]` 指定。 |
| (64,5) | 63 | 1 | 1 | 第 3 列包含一个非零元素，行由 `ir[1]` 指定。 |
| | | | 2 | 第 4 列不包含非零元素。 |
| | | | 2 | 第 5 列包含一个非零元素，行由 `ir[2]` 指定。 |
| | | | 3 | 第 6 列不包含非零元素。 |
| | | | 3 | 第 7 列不包含非零元素。 |
| | | | 3 | 第 8 列不包含非零元素。 |
| | | | 3 | 总共有三个非零元素。 |

此函数不会释放它所替换的现有数据分配的任何内存。要释放现有内存，请在调用 `mxSetJc` 之前，对 `mxGetJc` 返回的指针调用 `mxFree`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxsetdimensions.c`

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- `explore.c`

#### 另请参阅

`mxCreateSparse`、`mxGetIr`、`mxGetJc`、`mxSetIr`、`mxFree`

#### 版本历史

在 R2006a 之前引入

### mxSetM（C）

设置 mxArray 中的行数

#### C 语法

```c
#include "matrix.h"
void mxSetM(mxArray *pm, mwSize m);
```

#### 描述

`mxSetM` 设置指定 `mxArray` 中的行数。术语 *行* 指的是 `mxArray` 的第一维，无论其维度数量如何。调用 `mxSetN` 来设置列数。

你通常使用 `mxSetM` 来更改现有 `mxArray` 的形状。`mxSetM` 函数不会为 `pr`、`pi`、`ir` 或 `jc` 数组分配或释放任何空间。因此，如果你对 `mxSetM` 和 `mxSetN` 的调用增加了 `mxArray` 中的元素数量，那么请扩大 `pr`、`pi`、`ir` 和/或 `jc` 数组。调用 `mxRealloc` 来扩大它们。

如果调用 `mxSetM` 和 `mxSetN` 减少了 `mxArray` 中的元素数量，那么你可能希望减小 `pr`、`pi`、`ir` 和/或 `jc` 数组的大小，以更有效地使用堆空间。但是，减小大小不是强制性的。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 `mxArray` 数组的指针，指定为 `const mxArray*`。

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- `mxsetdimensions.c`

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `sincall.c`

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxGetM` | `mxGetN` | `mxSetN` | `mxRealloc`

### mxSetM（Fortran）

设置 mxArray 中的行数

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetM(pm, m)
mwPointer pm
mwSize m
```

#### 描述

`mxSetM` 设置指定 `mxArray` 中的行数。术语 *行* 指的是 `mxArray` 的第一维，无论其维度数量如何。调用 `mxSetN` 来设置列数。

你通常使用 `mxSetM` 来更改现有 `mxArray` 的形状。`mxSetM` 函数不会为 `pr`、`pi`、`ir` 或 `jc` 数组分配或释放任何空间。因此，如果你对 `mxSetM` 和 `mxSetN` 的调用增加了 `mxArray` 中的元素数量，那么请扩大 `pr`、`pi`、`ir` 和/或 `jc` 数组。调用 `mxRealloc` 来扩大它们。

如果调用 `mxSetM` 和 `mxSetN` 减少了 `mxArray` 中的元素数量，那么你可能希望减小 `pr`、`pi`、`ir` 和/或 `jc` 数组的大小，以更有效地使用堆空间。但是，减小大小不是强制性的。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 `mxArray` 数组的指针，指定为 `mwPointer`。

**m — 行数**
`mwSize`

行数，指定为 `mwSize`。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- `sincall.F`

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

`mxGetM` | `mxGetN` | `mxSetN` | `mxRealloc`

### mxSetN (C)

设置 mxArray 中的列数

#### C 语法

```c
#include "matrix.h"
void mxSetN(mxArray *pm, mwSize n);
```

#### 描述

mxSetN 设置指定 mxArray 中的列数。术语 *列* 始终指矩阵的第二个维度。调用 mxSetN 会强制 mxArray 具有两个维度。例如，如果 pm 指向一个具有三个维度的 mxArray，那么调用 mxSetN 会将该 mxArray 减少到两个维度。

您通常使用 mxSetN 来更改现有 mxArray 的形状。mxSetN 函数不会为 pr、pi、ir 或 jc 数组分配或释放任何空间。因此，如果您对 mxSetN 和 mxSetM 的调用增加了 mxArray 中的元素数量，那么请扩大 pr、pi、ir 和/或 jc 数组。

如果调用 mxSetM 和 mxSetN 减少了 mxArray 中的元素数量，那么您可能希望减小 pr、pi、ir 和/或 jc 数组的大小，以更有效地使用堆空间。但是，减小大小不是强制性的。

#### 输入参数

**pm — MATLAB 数组**
`const mxArray*`

指向 mxArray 数组的指针，指定为 `const mxArray*`。

**n — 列数**
`mwSize`

列数，指定为 `mwSize`。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxsetdimensions.c

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- sincall.c

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetM | mxGetN | mxSetM

### mxSetN (Fortran)

设置 mxArray 中的列数

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetN(pm, n)
mwPointer pm
mwSize n
```

#### 描述

mxSetN 设置指定 mxArray 中的列数。术语 *列* 始终指矩阵的第二个维度。调用 mxSetN 会强制 mxArray 具有两个维度。例如，如果 pm 指向一个具有三个维度的 mxArray，那么调用 mxSetN 会将该 mxArray 减少到两个维度。

您通常使用 mxSetN 来更改现有 mxArray 的形状。mxSetN 函数不会为 pr、pi、ir 或 jc 数组分配或释放任何空间。因此，如果您对 mxSetN 和 mxSetM 的调用增加了 mxArray 中的元素数量，那么请扩大 pr、pi、ir 和/或 jc 数组。

如果调用 mxSetM 和 mxSetN 减少了 mxArray 中的元素数量，那么您可能希望减小 pr、pi、ir 和/或 jc 数组的大小，以更有效地使用堆空间。但是，减小大小不是强制性的。

#### 输入参数

**pm — MATLAB 数组**
`mwPointer`

指向 mxArray 数组的指针，指定为 mwPointer。

**n — 列数**
`mwSize`

列数，指定为 mwSize。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：

- sincall.F

#### 版本历史

**在 R2006a 之前引入**

#### 另请参阅

mxGetM | mxGetN | mxSetM

### mxSetNzmax (C 和 Fortran)

设置非零元素的存储空间

#### C 语法

```c
#include "matrix.h"
void mxSetNzmax(mxArray *pm, mwSize nzmax);
```

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetNzmax(pm, nzmax)
mwPointer pm
mwSize nzmax
```

#### 参数

pm
指向稀疏 mxArray 的指针。

nzmax
mxCreateSparse 为容纳由 ir、pr 和 pi（如果存在）指向的数组而分配的元素数量。将 nzmax 设置为大于或等于 mxArray 中的非零元素数量，但小于或等于行数乘以列数。如果您指定 nzmax 的值为 0，则 mxSetNzmax 会将 nzmax 的值设置为 1。

#### 描述

使用 mxSetNzmax 为指定的稀疏 mxArray 的 nzmax 字段分配一个新值。nzmax 字段保存稀疏 mxArray 中非零元素的最大数量。

ir、pr 和 pi（如果存在）数组中的元素数量必须等于 nzmax。因此，在调用 mxSetNzmax 之后，您必须更改 ir、pr 和 pi 数组的大小。要更改其中一个数组的大小：

1. 使用指向该数组的指针调用 mxRealloc，将大小设置为 nzmax 的新值。
2. 调用适当的 mxSet 例程（mxSetIr、mxSetDoubles 或 mxSetComplexDoubles）以将新内存区域设置为当前内存区域。

确定 nzmax 大小的方法：

- 将 nzmax 设置为等于或略大于稀疏 mxArray 中的非零元素数量。这种方法可以节省宝贵的堆空间。
- 将 nzmax 设置为等于 mxArray 中的元素总数。这种方法可以消除（或至少减少）昂贵的重新分配。

#### 示例

请参阅 `matlabroot/extern/examples/mx` 中的以下示例：

- mxsetnzmax.c

#### 版本历史

在 R2006a 之前引入

#### 另请参阅

mxGetNzmax | mxRealloc

### mxSetPi (C)

（不推荐）在 mxDOUBLE_CLASS 数组中设置虚部数据元素

> 注意 mxSetPi 在交错复数 API 中不可用。请改用 mxSetComplexDoubles。有关更多信息，请参阅“兼容性注意事项”。

#### C 语法

```c
#include "matrix.h"
void mxSetPi(mxArray *pm, double *pi);
```

#### 描述

使用 mxSetPi 设置指定 mxArray 的虚部数据。

大多数 mxCreate* 函数可以选择性地分配堆空间来保存虚部数据。如果您在调用 mxCreate* 函数时分配了堆空间，那么请不要使用 mxSetPi 来初始化数组的虚部元素。而是调用此函数用新值替换现有值。分配堆空间的示例包括将 ComplexFlag 设置为 mxCOMPLEX 或将 pi 设置为非 NULL 值。

mxSetPi 函数不会释放为其替换的现有数据分配的任何内存。要释放现有内存，请对 mxGetPi 返回的指针调用 mxFree。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mxArray *

指向类型为 mxDOUBLE_CLASS 的 MATLAB 数组的指针，指定为 mxArray *。

**pi — 指向数据数组的指针**
double *

指向 mxArray 内数据数组虚部第一个 mxDouble 元素的指针，指定为 double *。数组中的每个元素都包含一个值的虚部。

该数组必须位于动态内存中。调用 mxCalloc 来分配此内存。不要使用 ANSI C 的 calloc 函数，因为它可能导致内存对齐问题，从而导致程序终止。如果 pi 指向静态内存，则可能导致内存泄漏和其他内存错误。

#### 版本历史

**在 R2006a 之前引入**

**R2018a：不要使用独立复数 API**
*从 R2018a 开始不推荐使用*

请在交错复数 API 中使用 `mxSetComplexDoubles` 函数，而不是 `mxSetPr` 和 `mxSetPi`。此函数会验证输入数组是否为复数且类型为 `mxDOUBLE_CLASS`。

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。有关更多信息，请参阅：

- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”
- “升级 MEX 文件以使用交错复数 API”
- 示例 `arrayFillSetPr.c`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

**R2018a：使用交错复数 API 构建 `mxSetPi` 时出错**
从 R2018a 开始出错

`mxSetPi` 函数仅在独立复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2017b myMexFile.c
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mxSetComplexDoubles`

#### 主题

- `arrayFillSetPr.c`
- “C MEX 文件中的类型化数据访问”
- “MEX 函数中对交错复数 API 的 MATLAB 支持”

### mxSetPi (Fortran)

（不推荐）在 mxDOUBLE_CLASS 数组中设置虚部数据元素

> **注意** mxSetPi 在交错复数 API 中不可用。请改用 mxSetComplexDoubles。有关更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```fortran
#include "fintrf.h"
subroutine mxSetPi(pm, pi)
mwPointer pm, pi
```

#### 描述

使用 mxSetPi 设置指定 mxArray 的虚部数据。

大多数 mxCreate* 函数可以选择性地分配堆空间来保存虚部数据。如果您在调用 mxCreate* 函数时分配了堆空间，那么请不要使用 mxSetPi 来初始化数组的虚部元素。而是调用此函数用新值替换现有值。分配堆空间的示例包括将 ComplexFlag 设置为 mxCOMPLEX 或将 pi 设置为非 0 值。

mxSetPi 函数不会释放为其替换的现有数据分配的任何内存。要释放现有内存，请对 mxGetPi 返回的指针调用 mxFree。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mwPointer

指向类型为 mxDOUBLE_CLASS 的 MATLAB 数组的指针，指定为 mwPointer。

**pi — 指向数据数组的指针**
mwPointer

指向 mxArray 内数据数组虚部第一个 mxDouble 元素的指针，指定为 mwPointer。数组中的每个元素都包含一个值的虚部。

该数组必须位于动态内存中；调用 mxCalloc 来分配此内存。如果 pi 指向静态内存，则可能导致内存泄漏和其他内存错误。

#### 版本历史

**在 R2006a 之前引入**

**R2018b：不要使用独立复数 API**
*从 R2018b 开始不推荐使用*

在交错复数 API 中，请使用 `mxSetComplexDoubles` 函数，而不是 `mxSetPr` 和 `mxSetPi`。此函数会验证输入数组是否为复数且类型为 `mxDOUBLE_CLASS`。

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。更多信息，请参阅：

-   "C MEX 文件中的类型化数据访问"
-   "MATLAB 对 MEX 函数中交错复数 API 的支持"
-   "升级 MEX 文件以使用交错复数 API"

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018b：使用交错复数 API 构建 `mxSetPi` 时出错

从 R2018b 开始出现错误

`mxSetPi` 函数仅在分离复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2017b myMexFile.F
```

使用此函数构建的现有 MEX 文件将继续运行。

#### 另请参阅

`mxSetComplexDoubles`

#### 主题

"C MEX 文件中的类型化数据访问"
"MATLAB 对 MEX 函数中交错复数 API 的支持"

### mxSetPr (C)

（不推荐）设置 mxDOUBLE_CLASS 数组中的实数数据元素

> **注意** mxSetPr 在交错复数 API 中不可用。请改用 mxSetDoubles 或 mxSetComplexDoubles。更多信息，请参阅“兼容性注意事项”。

#### C 语法

```
#include "matrix.h"
void mxSetPr(mxArray *pm, double *pr);
```

#### 说明

mxSetPr 函数设置实数 mxDOUBLE_CLASS 数组 `pm` 的实数数据。如果您使用交错复数 API（`mex -R2018a` 选项）构建，并且 `pm` 是复数，则该函数将终止 MEX 文件并将控制权返回给 MATLAB 提示符。在非 MEX 文件应用程序中，该函数返回 NULL。

调用 `mxIsDouble` 以验证 mxArray 类型。调用 `mxIsComplex` 以确定数据是否为实数。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，您通常不会使用此函数来初始化数组的实数元素。而是调用此函数用新值替换现有值。

`mxSetPr` 函数不会释放为现有数据分配的内存。要释放现有内存，请对 `mxGetPr` 返回的指针调用 `mxFree`。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mxArray *

指向类型为 `mxDOUBLE_CLASS` 的 MATLAB 数组的指针，指定为 `mxArray *`。

**pr — 指向数据数组的指针**
double *

指向 mxArray 内数据数组实数部分的第一个 `mxDouble` 元素的指针，指定为 `double *`。数组中的每个元素包含一个值的实数分量。

数组必须位于动态内存中。调用 `mxMalloc` 分配此内存。不要使用 ANSI C 的 `calloc` 函数，这可能导致内存对齐问题，从而导致程序终止。如果 `pr` 指向静态内存，则可能导致内存泄漏和其他内存错误。

#### 版本历史记录

**在 R2006a 之前引入**

##### R2018a：不要使用分离复数 API

从 R2018a 开始不推荐使用

对于类型为 `mxDOUBLE_CLASS` 的实数数组，请使用交错复数 API 中的 `mxSetDoubles` 函数。对于类型为 `mxDOUBLE_CLASS` 的复数数组，请使用 `mxSetComplexDoubles`。这些函数会验证输入的类型和复数性。

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。更多信息，请参阅：

-   "C MEX 文件中的类型化数据访问"
-   "MATLAB 对 MEX 函数中交错复数 API 的支持"
-   "升级 MEX 文件以使用交错复数 API"
-   示例 `fulltosparse.c`

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018a：在使用交错复数 API 构建的应用程序中对复数 mxArray 调用 mxSetPr 时出现运行时错误

从 R2018a 开始出现错误

请改用 `mxSetComplexDoubles` 函数，而不是 `mxSetPr` 和 `mxGetPi`。有关如何更新使用 `mxSetPr` 的代码的示例，请参阅 `mxsetnzmax.c`。

#### 另请参阅

`mxSetDoubles` | `mxSetComplexDoubles`

#### 主题

`fulltosparse.c`
`mxsetnzmax.c`
"C MEX 文件中的类型化数据访问"
"MATLAB 对 MEX 函数中交错复数 API 的支持"

### mxSetPr (Fortran)

（不推荐）设置 mxDOUBLE_CLASS 数组中的实数数据元素

> **注意** mxSetPr 在交错复数 API 中不可用。请改用 mxSetDoubles 或 mxSetComplexDoubles。更多信息，请参阅“兼容性注意事项”。

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetPr(pm, pr)
mwPointer pm, pr
```

#### 说明

mxSetPr 函数设置实数 mxDOUBLE_CLASS 数组 `pm` 的实数数据。如果您使用交错复数 API（`mex -R2018a` 选项）构建，并且 `pm` 是复数，则该函数将终止 MEX 文件并将控制权返回给 MATLAB 提示符。在非 MEX 文件应用程序中，该函数返回 0。

调用 `mxIsDouble` 以验证 mxArray 类型。调用 `mxIsComplex` 以确定数据是否为实数。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，您通常不会使用此函数来初始化数组的实数元素。而是调用此函数用新值替换现有值。

`mxSetPr` 函数不会释放为现有数据分配的内存。要释放现有内存，请对 `mxGetPr` 返回的指针调用 `mxFree`。

#### 输入参数

**pm — 指向 MATLAB 数组的指针**
mwPointer

指向类型为 `mxDOUBLE_CLASS` 的 MATLAB 数组的指针，指定为 `mwPointer`。

**pr — 指向数据数组的指针**
mwPointer

指向 mxArray 内数据数组实数部分的第一个 `mxDouble` 元素的指针，指定为 `mwPointer`。数组中的每个元素包含一个值的实数分量。

数组必须位于动态内存中。调用 `mxMalloc` 分配此内存。如果 `pr` 指向静态内存，则可能导致内存泄漏和其他内存错误。

#### 版本历史记录

在 R2006a 之前引入

##### R2018b：不要使用分离复数 API

从 R2018b 开始不推荐使用

对于类型为 `mxDOUBLE_CLASS` 的实数数组，请使用交错复数 API 中的 `mxSetDoubles` 函数。对于类型为 `mxDOUBLE_CLASS` 的复数数组，请使用 `mxSetComplexDoubles`。这些函数会验证输入的类型和复数性。

MathWorks 建议您创建 MEX 文件并更新现有的 MEX 文件，以使用交错复数 API 中的类型化数据访问函数。更多信息，请参阅：

-   "C MEX 文件中的类型化数据访问"
-   "MATLAB 对 MEX 函数中交错复数 API 的支持"
-   "升级 MEX 文件以使用交错复数 API"

要构建 MEX 文件，请使用 `-R2018a` 选项调用 `mex`。

##### R2018b：在使用交错复数 API 构建的应用程序中对复数 mxArray 调用 mxSetPr 时出现运行时错误

从 R2018b 开始出现错误

请改用 `mxSetComplexDoubles` 函数，而不是 `mxSetPr` 和 `mxSetPi`。

#### 另请参阅

`mxSetDoubles` | `mxSetComplexDoubles`

#### 主题

"C MEX 文件中的类型化数据访问"
"MATLAB 对 MEX 函数中交错复数 API 的支持"

### mxSetProperty (C 和 Fortran)

设置 MATLAB 对象的公共属性值

#### C 语法

```
#include "matrix.h"
void mxSetProperty(mxArray *pa, mwIndex index,
    const char *propname, const mxArray *value);
```

#### Fortran 语法

```
#include "fintrf.h"
subroutine mxSetProperty(pa, index, propname, value)
mwPointer pa, value
mwIndex index
character*(*) propname
```

#### 参数

pa
    指向 mxArray 的指针，该 mxArray 是一个对象。

index
    对象数组中所需元素的索引。

    在 C 中，mxArray 的第一个元素索引为 0。最后一个元素的索引为 N-1，其中 N 是数组中的元素数量。在 Fortran 中，mxArray 的第一个元素索引为 1。最后一个元素的索引为 N，其中 N 是数组中的元素数量。

propname
    您要赋值的属性的名称。

value
    您要赋值的 mxArray 的指针。

#### 说明

使用 `mxSetProperty` 为指定属性赋值。用伪 C 术语来说，`mxSetProperty` 执行赋值：

```
pa[index].propname = value;
```

属性 `propname` 必须是现有的公共属性，并且 `index` 必须在 mxArray 的边界内。要测试索引值，请使用 `mxGetNumberOfElements` 或 `mxGetM` 和 `mxGetN` 函数。

`mxSetProperty` 在将值赋给新属性值之前会创建该值的副本。如果该属性使用大量内存，则创建副本可能会成为问题。堆中必须有足够的内存来保存该值的副本。

#### 局限性

-   对于独立应用程序（例如使用 MATLAB 引擎 API 构建的应用程序），不支持 `mxSetProperty`。
-   不支持 `datetime` 类型的属性。

#### 版本历史

在 R2008a 中引入

#### 另请参阅

mxGetProperty | “setProperty”（第 1-147 页）

### mxGetDoubles (C)

mxDOUBLE_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxDouble *mxGetDoubles(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxDOUBLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxDouble * | NULL`

指向数据中第一个 mxDouble 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxDOUBLE_CLASS 数组：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxDOUBLE_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

-   explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxGetComplexDoubles | mxSetDoubles

### mxGetComplexDoubles (C)

mxDOUBLE_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexDouble *mxGetComplexDoubles(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxDOUBLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexDouble *`

指向数据中第一个 mxComplexDouble 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxDOUBLE_CLASS 数组：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxDOUBLE_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

-   explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxGetDoubles | mxSetComplexDoubles

### mxSetDoubles (C)

设置 mxDOUBLE_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetDoubles(mxArray *pa, mxDouble *dt);
```

#### 描述

使用 `mxSetDoubles` 在指定数组中设置 mxDouble 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxDOUBLE_CLASS 数组的指针。

**dt — 数据数组**
`mxDouble *`

指向数据数组中第一个 mxDouble 元素的指针。dt 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxDOUBLE_CLASS 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行不成功。如果函数执行不成功，则：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetDoubles | mxSetComplexDoubles

### mxSetComplexDoubles (C)

设置 mxDOUBLE_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexDoubles(mxArray *pa, mxComplexDouble *dt);
```

#### 描述

使用 `mxSetComplexDoubles` 在指定数组中设置 mxComplexDouble 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxDOUBLE_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexDouble *`

指向数据数组中第一个 mxComplexDouble 元素的指针。dt 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxDOUBLE_CLASS 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行不成功。如果函数执行不成功，则：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。您可以将此示例用作任何 C 数值类型（包括复数）的模式。假设您有一个包含以下值的数组。

```
2.0 + 3.0i
3.0 + 4.0i
```

要修改此示例以使用复数 `mxDouble` 数据：

-   声明数据变量

```c
mxComplexDouble *dynamicData;
const mxComplexDouble data[] = {{2.0, 3.0}, {3.0, 4.0}};
```

-   使用 `mxCOMPLEX` 参数调用 `mxCreateNumericMatrix`
-   将 `mxSetDoubles` 替换为 `mxSetComplexDoubles`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxGetComplexDoubles` | `mxSetDoubles`

### mxGetInt16s (C)

mxINT16_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxInt16 *mxGetInt16s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxInt16 *`

指向数据中第一个 mxInt16 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT16_CLASS 数组：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT16_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

-   explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetInt16s` | `mxGetUint16s` | `mxGetComplexInt16s`

### mxGetComplexInt16s (C)

mxINT16_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexInt16 *mxGetComplexInt16s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexInt16 *`

指向数据中第一个 mxComplexInt16 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT16_CLASS 数组：

-   MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
-   独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT16_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

-   explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetComplexInt16s | mxGetInt16s

### mxSetInt16s (C)

设置 mxINT16_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetInt16s(mxArray *pa, mxInt16 *dt);
```

#### 说明

使用 mxSetInt16s 在指定数组中设置 mxInt16 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxINT16_CLASS 数组的指针。

**dt — 数据数组**
`mxInt16 *`

指向数据数组的第一个 mxInt16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxINT16_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 int16 数据：

- 将数据变量声明为 `mxInt16`
- 使用数值类型 `mxINT16_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetInt16s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史记录

**在 R2018a 中引入**

#### 另请参阅

`mxGetInt16s` | `mxSetUint16s` | `mxSetComplexInt16s`

### mxSetComplexInt16s (C)

设置 mxINT16_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexInt16s(mxArray *pa, mxComplexInt16 *dt);
```

#### 说明

使用 mxSetComplexInt16s 在指定数组中设置 mxComplexInt16 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxINT16_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexInt16 *`

指向数据数组的第一个 mxComplexInt16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxINT16_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetComplexPr.c 示例，该示例将现有复数数值数据复制到 mxArray 中。示例中的数据定义为 mxComplexDouble。您可以将此示例用作任何复数 C 数值类型的模板。要修改此示例以用于复数 int16 数据：

- 将数据变量声明为 mxComplexInt16
- 使用数值类型 mxINT16_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetComplexInt16s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史记录

在 R2018a 中引入

#### 另请参阅

mxGetComplexInt16s | mxSetInt16s

### mxGetInt32s (C)

mxINT32_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxInt32 *mxGetInt32s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxInt32 *`

指向数据的第一个 mxInt32 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT32_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史记录

**在 R2018a 中引入**

#### 另请参阅

`mxSetInt32s` | `mxGetUint32s` | `mxGetComplexInt32s`

### mxGetComplexInt32s (C)

mxINT32_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexInt32 *mxGetComplexInt32s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexInt32 *`

指向数据的第一个 mxComplexInt32 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT32_CLASS 数组。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史记录

**在 R2018a 中引入**

## 1 API 参考

#### 另请参阅

mxSetComplexInt32s | mxGetInt32s

### mxSetInt32s (C)

设置 mxINT32_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetInt32s(mxArray *pa, mxInt32 *dt);
```

#### 说明

使用 mxSetInt32s 在指定数组中设置 mxInt32 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxINT32_CLASS 数组的指针。

**dt — 数据数组**
`mxInt32 *`

指向数据数组的第一个 mxInt32 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxINT32_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 int32 数据：

- 将数据变量声明为 mxInt32
- 使用数值类型 mxINT32_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetInt32s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史记录

在 R2018a 中引入

#### 另请参阅

mxGetInt32s | mxSetUint32s | mxSetComplexInt32s

### mxSetComplexInt32s (C)

设置 mxINT32_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexInt32s(mxArray *pa, mxComplexInt32 *dt);
```

#### 描述

使用 `mxSetComplexInt32s` 在指定数组中设置 `mxComplexInt32` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxINT32_CLASS` 数组的指针。

**dt — 数据数组**
`mxComplexInt32 *`

指向数据数组的第一个 `mxComplexInt32` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 `mxArray` 不是非共享的 `mxINT32_CLASS` 数组，或者数据不是使用 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetComplexPr.c` 示例，该示例将现有的复数数据复制到 `mxArray` 中。示例中的数据定义为 `mxComplexDouble`。你可以将此示例作为任何复数 C 数值类型的模板。要修改此示例以用于复数 int32 数据：

- 将数据变量声明为 `mxComplexInt32`
- 使用数值类型 `mxINT32_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetComplexInt32s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

`mxGetComplexInt32s` | `mxSetInt32s`

### mxGetInt64s (C)

mxINT64_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxInt64 *mxGetInt64s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 `mxINT64_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxInt64 *`

指向数据的第一个 `mxInt64` 元素的指针。如果 `pa` 为 NULL，则函数返回 NULL。

如果 `mxArray` 不是 `mxINT64_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 `pa` 为空或不是 `mxINT64_CLASS` 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetInt64s` | `mxGetUint64s` | `mxGetComplexInt64s`

### mxGetComplexInt64s (C)

mxINT64_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexInt64 *mxGetComplexInt64s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 `mxINT64_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexInt64 *`

指向数据的第一个 `mxComplexInt64` 元素的指针。如果 `pa` 为 NULL，则函数返回 NULL。

如果 `mxArray` 不是 `mxINT64_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 `pa` 为空或不是 `mxINT64_CLASS` 数组。

#### 示例

请参阅 *matlabroot*/extern/examples/mex 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetComplexInt64s` | `mxGetInt64s`

### mxSetInt64s (C)

设置 mxINT64_CLASS 数组中的数据元素

#### C 语法

```
#include "matrix.h"
int mxSetInt64s(mxArray *pa, mxInt64 *dt);
```

#### 描述

使用 `mxSetInt64s` 设置指定 `mxArray` 的 `mxInt64` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxINT64_CLASS` 数组的指针。

**dt — 数据数组**
`mxInt64 *`

指向数据数组的第一个 `mxInt64` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 `mxArray` 不是非共享的 `mxINT64_CLASS` 数组，或者数据不是使用 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetPr.c` 示例，该示例将现有数据复制到 `mxArray` 中。示例中的数据定义为 `mxDouble`。要修改此示例以用于 int64 数据：

- 将数据变量声明为 `mxInt64`
- 使用数值类型 `mxINT64_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetInt64s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxGetInt64s` | `mxSetUint64s` | `mxSetComplexInt64s`

### mxSetComplexInt64s (C)

设置 mxINT64_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexInt64s(mxArray *pa, mxComplexInt64 *dt);
```

#### 描述

使用 `mxSetComplexInt64s` 在指定数组中设置 `mxComplexInt64` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxINT64_CLASS` 数组的指针。

**dt — 数据数组**
`mxComplexInt64 *`

指向数据数组的第一个 `mxComplexInt64` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 `mxArray` 不是非共享的 `mxINT64_CLASS` 数组，或者数据不是使用 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetComplexPr.c` 示例，该示例将现有的复数数据复制到 `mxArray` 中。示例中的数据定义为 `mxComplexDouble`。你可以将此示例作为任何复数 C 数值类型的模板。要修改此示例以用于复数 int64 数据：

- 将数据变量声明为 `mxComplexInt64`
- 使用数值类型 `mxINT64_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetComplexInt64s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

`mxGetComplexInt64s` | `mxSetInt64s`

### mxGetInt8s (C)

mxINT8_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxInt8 *mxGetInt8s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxInt8 *`

指向数据中第一个 mxInt8 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT8_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetInt8s | mxGetUint8s | mxGetComplexInt8s`

### mxGetComplexInt8s (C)

mxINT8_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexInt8 *mxGetComplexInt8s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexInt8 *`

指向数据中第一个 mxComplexInt8 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxINT8_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetComplexInt8s | mxGetInt8s

### mxSetInt8s (C)

设置 mxINT8_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetInt8s(mxArray *pa, mxInt8 *dt);
```

#### 说明

使用 mxSetInt8s 在指定数组中设置 mxInt8 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxINT8_CLASS 数组的指针。

**dt — 数据数组**
`mxInt8 *`

指向数据数组中第一个 mxInt8 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxINT8_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 int8 数据：

- 将数据变量声明为 mxInt8
- 使用数值类型 mxINT8_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetInt8s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetInt8s | mxSetUint8s | mxSetComplexInt8s

### mxSetComplexInt8s (C)

设置 mxINT8_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexInt8s(mxArray *pa, mxComplexInt8 *dt);
```

#### 说明

使用 mxSetComplexInt8s 在指定数组中设置 mxComplexInt8 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxINT8_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexInt8 *`

指向数据数组中第一个 mxComplexInt8 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxINT8_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetComplexPr.c 示例，该示例将现有复数数值数据复制到 mxArray 中。示例中的数据定义为 mxComplexDouble。您可以将此示例用作任何复数 C 数值类型的模板。要修改此示例以用于复数 int8 数据：

- 将数据变量声明为 mxComplexInt8
- 使用数值类型 mxINT8_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetComplexInt8s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetComplexInt8s | mxSetInt8s

### mxGetSingles (C)

mxSINGLE_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxSingle *mxGetSingles(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxSINGLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxSingle *`

指向数据中第一个 mxSingle 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxSINGLE_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxSINGLE_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetSingles | mxGetComplexSingles`

### mxGetComplexSingles (C)

mxSINGLE_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexSingle *mxGetComplexSingles(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxSINGLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexSingle *`

指向数据中第一个 mxComplexSingle 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxSINGLE_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxSINGLE_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetComplexSingles | mxGetSingles

### mxSetSingles (C)

设置 mxSINGLE_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
int mxSetSingles(mxArray *pa, mxSingle *dt);
```

#### 说明

使用 mxSetSingles 在指定数组中设置 mxSingle 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxSINGLE_CLASS 数组的指针。

**dt — 数据数组**
`mxSingle *`

指向数据数组的第一个 mxSingle 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是未共享的 mxSINGLE_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于单精度数据：

- 将数据变量声明为 mxSingle
- 使用数值类型 mxSINGLE_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetSingles，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```bash
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxSetComplexSingles | mxGetSingles

### mxSetComplexSingles (C)

设置 mxSINGLE_CLASS 数组中的复数数据元素

#### C 语法

```c
#include "matrix.h"
int mxSetComplexSingles(mxArray *pa, mxComplexSingle *dt);
```

#### 说明

使用 mxSetComplexSingles 在指定数组中设置 mxComplexSingle 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxSINGLE_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexSingle *`

指向数据数组的第一个 mxComplexSingle 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是未共享的 mxSINGLE_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetComplexPr.c 示例，该示例将现有复数数值数据复制到 mxArray 中。示例中的数据定义为 mxComplexDouble。您可以将此示例用作任何复数 C 数值类型的模板。要修改此示例以用于复数单精度数据：

- 将数据变量声明为 mxComplexSingle
- 使用数值类型 mxSINGLE_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetComplexSingles，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```bash
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxSetSingles | mxGetComplexSingles

### mxGetUint16s (C)

获取 mxUINT16_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
mxUint16 *mxGetUint16s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxUint16 *`

指向数据的第一个 mxUint16 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT16_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT16_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```bash
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetUint16s` | `mxGetInt16s` | `mxGetComplexUint16s`

### mxGetComplexUint16s (C)

获取 mxUINT16_CLASS 数组中的复数数据元素

#### C 语法

```c
#include "matrix.h"
mxComplexUint16 *mxGetComplexUint16s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexUint16 *`

指向数据的第一个 mxComplexUint16 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT16_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT16_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```bash
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

## 1 API 参考

#### 另请参阅

mxSetComplexUint16s | mxGetUint16s

### mxSetUint16s (C)

设置 mxUINT16_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
int mxSetUint16s(mxArray *pa, mxUint16 *dt);
```

#### 说明

使用 mxSetUint16s 在指定数组中设置 mxUint16 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxUINT16_CLASS 数组的指针。

**dt — 数据数组**
`mxUint16 *`

指向数据数组的第一个 mxUint16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是未共享的 mxUINT16_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetPr.c 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 uint16 数据：

- 将数据变量声明为 mxUint16
- 使用数值类型 mxUINT16_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetUint16s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```bash
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetUint16s | mxSetComplexUint16s | mxSetInt16s

### mxSetComplexUint16s (C)

设置 mxUINT16_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexUint16s(mxArray *pa, mxComplexUint16 *dt);
```

#### 描述

使用 `mxSetComplexUint16s` 在指定数组中设置 `mxComplexUint16` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxUINT16_CLASS` 数组的指针。

**dt — 数据数组**
`mxComplexUint16 *`

指向数据数组中第一个 `mxComplexUint16` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 `NULL`，则函数返回 0。

当 `mxArray` 不是非共享的 `mxUINT16_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetComplexPr.c` 示例，该示例将现有的复数数据复制到 `mxArray` 中。示例中的数据定义为 `mxComplexDouble`。您可以将此示例用作任何复数 C 数值类型的模板。要将此示例修改为复数 `uint16` 数据：

- 将数据变量声明为 `mxComplexUint16`
- 使用数值类型 `mxUINT16_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetComplexUint16s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxGetComplexUint16s` | `mxSetUint16s`

### mxGetUint32s (C)

mxUINT32_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
mxUint32 *mxGetUint32s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 `mxUINT32_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxUint32 *`

指向数据中第一个 `mxUint32` 元素的指针。如果 `pa` 为 `NULL`，则函数返回 `NULL`。

如果 `mxArray` 不是 `mxUINT32_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。返回 `NULL` 值表示 `pa` 为空或不是 `mxUINT32_CLASS` 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetUint32s | mxGetInt32s | mxGetComplexUint32s

### mxGetComplexUint32s (C)

mxUINT32_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
mxComplexUint32 *mxGetComplexUint32s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 `mxUINT32_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexUint32 *`

指向数据中第一个 `mxComplexUint32` 元素的指针。如果 `pa` 为 `NULL`，则函数返回 `NULL`。

如果 `mxArray` 不是 `mxUINT32_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 `NULL`。返回 `NULL` 值表示 `pa` 为空或不是 `mxUINT32_CLASS` 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetComplexUint32s | mxGetUint32s

### mxSetUint32s (C)

设置 mxUINT32_CLASS 数组中的实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetUint32s(mxArray *pa, mxUint32 *dt);
```

#### 描述

使用 `mxSetUint32s` 在指定数组中设置 `mxUint32` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxUINT32_CLASS` 数组的指针。

**dt — 数据数组**
`mxUint32 *`

指向数据数组中第一个 `mxUint32` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 `NULL`，则函数返回 0。

当 `mxArray` 不是非共享的 `mxUINT32_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetPr.c` 示例，该示例将现有数据复制到 `mxArray` 中。示例中的数据定义为 `mxDouble`。要将此示例修改为 `uint32` 数据：

- 将数据变量声明为 `mxUint32`
- 使用数值类型 `mxUINT32_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetUint32s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetUint32s | mxSetInt32s | mxSetComplexUint32s

### mxSetComplexUint32s (C)

设置 mxUINT32_CLASS 数组中的复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexUint32s(mxArray *pa, mxComplexUint32 *dt);
```

#### 描述

使用 `mxSetComplexUint32s` 在指定的 `mxArray` 中设置 `mxUint32` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 `mxUINT32_CLASS` 数组的指针。

**dt — 数据数组**
`mxComplexUint32 *`

指向数据数组中第一个 `mxComplexUint32` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 `NULL`，则函数返回 0。

当 `mxArray` 不是非共享的 `mxUINT32_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetComplexPr.c` 示例，该示例将现有的复数数据复制到 `mxArray` 中。示例中的数据定义为 `mxComplexDouble`。您可以将此示例用作任何复数 C 数值类型的模板。要将此示例修改为复数 `uint32` 数据：

- 将数据变量声明为 `mxComplexUint32`
- 使用数值类型 `mxUINT32_CLASS` 调用 `mxCreateNumericMatrix`
- 将 `mxSetDoubles` 替换为 `mxSetComplexUint32s`，以将 C 数组放入 `mxArray`

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetComplexUint32s | mxSetUint32s

### mxGetUint64s (C)

mxUINT64_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
mxUint64 *mxGetUint64s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxUint64 *`

指向数据中第一个 mxUint64 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT64_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetUint64s` | `mxGetInt64s` | `mxGetComplexUint64s`

### mxGetComplexUint64s (C)

mxUINT64_CLASS 数组中的复数数据元素

#### C 语法

```c
#include "matrix.h"
mxComplexUint64 *mxGetComplexUint64s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexUint64 *`

指向数据中第一个 mxComplexUint64 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT64_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetComplexUint64s` | `mxGetUint64s`

### mxSetUint64s (C)

设置 mxUINT64_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
int mxSetUint64s(mxArray *pa, mxUint64 *dt);
```

#### 描述

使用 mxSetUint64s 在指定数组中设置 mxUint64 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxUINT64_CLASS 数组的指针。

**dt — 数据数组**
`mxUint64 *`

指向数据数组中第一个 mxUint64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 `int` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 mxArray 不是未共享的 mxUINT64_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetPr.c` 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 uint64 数据：

- 将数据变量声明为 mxUint64
- 使用数值类型 mxUINT64_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetUint64s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```c
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

`mxGetUint64s` | `mxSetInt64s` | `mxSetComplexUint64s`

### mxSetComplexUint64s (C)

设置 mxUINT64_CLASS 数组中的复数数据元素

#### C 语法

```c
#include "matrix.h"
int mxSetComplexUint64s(mxArray *pa, mxComplexUint64 *dt);
```

#### 描述

使用 mxSetComplexUint64s 在指定数组中设置复数 mxComplexUint64 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxUINT64_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexUint64 *`

指向数据数组中第一个 mxComplexUint64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 形式返回。如果成功，则函数返回 1。

如果 pa 为 NULL，则函数返回 0。

当 mxArray 不是未共享的 mxUINT64_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 matlabroot/extern/examples/refbook 文件夹中的 arrayFillSetComplexPr.c 示例，该示例将现有复数数值数据复制到 mxArray 中。示例中的数据定义为 mxComplexDouble。您可以将此示例用作任何复数 C 数值类型的模板。要修改此示例以用于复数 uint64 数据：

- 将数据变量声明为 mxComplexUint64
- 使用数值类型 mxUINT64_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetComplexUint64s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```c
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

`mxGetComplexUint64s` | `mxSetUint64s`

### mxGetUint8s (C)

mxUINT8_CLASS 数组中的实数数据元素

#### C 语法

```c
#include "matrix.h"
mxUint8 *mxGetUint8s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxUint8 *`

指向数据中第一个 mxUint8 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT8_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

`mex -R2018a myMexFile.c`

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

`mxSetUint8s` | `mxGetInt8s` | `mxGetComplexUint8s`

### mxGetComplexUint8s (C)

mxUINT8_CLASS 数组中的复数数据元素

#### C 语法

```c
#include "matrix.h"
mxComplexUint8 *mxGetComplexUint8s(const mxArray *pa);
```

#### 输入参数

**pa — MATLAB 数组**
`const mxArray *`

指向 mxUINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mxComplexUint8 *`

指向数据中第一个 mxComplexUint8 元素的指针。如果 pa 为 NULL，则函数返回 NULL。

如果 mxArray 不是 mxUINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 NULL。返回 NULL 值表示 pa 为空或不是 mxUINT8_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/mex` 中的以下示例：

- explore.c

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.c，请输入：

```c
mex -R2018a myMexFile.c
```

#### 版本历史

**在 R2018a 中引入**

#### 另请参阅

mxSetComplexUint8s | mxGetUint8s

### mxSetUint8s (C)

在 mxUINT8_CLASS 数组中设置实数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetUint8s(mxArray *pa, mxUint8 *dt);
```

#### 说明

使用 mxSetUint8s 在指定数组中设置 mxUint8 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxUINT8_CLASS 数组的指针。

**dt — 数据数组**
`mxUint8 *`

指向数据数组的第一个 mxUint8 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 类型返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxUINT8_CLASS 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetPr.c` 示例，该示例将现有数据复制到 mxArray 中。示例中的数据定义为 mxDouble。要修改此示例以用于 uint8 数据：

- 将数据变量声明为 mxUint8
- 使用数值类型 mxUINT8_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetUint8s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetUint8s | mxSetInt8s | mxSetComplexUint8s

### mxSetComplexUint8s (C)

在 mxUINT8_CLASS 数组中设置复数数据元素

#### C 语法

```
#include "matrix.h"
int mxSetComplexUint8s(mxArray *pa, mxComplexUint8 *dt);
```

#### 说明

使用 mxSetComplexUint8s 在指定数组中设置 mxComplexUint8 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mxArray *`

指向 mxUINT8_CLASS 数组的指针。

**dt — 数据数组**
`mxComplexUint8 *`

指向数据数组的第一个 mxComplexUint8 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`int`

函数状态，以 int 类型返回。如果成功，则函数返回 1。

如果 `pa` 为 NULL，则函数返回 0。

当 mxArray 不是非共享的 mxUINT8_CLASS 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 文件夹中的 `arrayFillSetComplexPr.c` 示例，该示例将现有复数数值数据复制到 mxArray 中。示例中的数据定义为 mxComplexDouble。您可以将此示例作为任何复数 C 数值类型的模板。要修改此示例以用于复数 uint8 数据：

- 将数据变量声明为 mxComplexUint8
- 使用数值类型 mxUINT8_CLASS 调用 mxCreateNumericMatrix
- 将 mxSetDoubles 替换为 mxSetComplexUint8s，以将 C 数组放入 mxArray

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.c`，请输入：

```
mex -R2018a myMexFile.c
```

#### 版本历史

在 R2018a 中引入

#### 另请参阅

mxGetComplexUint8s | mxSetUint8s

### mxGetDoubles (Fortran)

mxDOUBLE_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetDoubles(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxDOUBLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer | 0`

指向数据的第一个 mxDouble 元素的指针。如果 `pa` 为 0，则函数返回 0。

如果 mxArray 不是 mxDOUBLE_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 `pa` 为空或不是 mxDOUBLE_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetDoubles (Fortran)

### mxGetComplexDoubles (Fortran)

mxDOUBLE_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexDoubles(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer | 0`

指向 mxDOUBLE_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据的第一个 mxComplexDouble 元素的指针。如果 `pa` 为 0，则函数返回 0。

如果 mxArray 不是 mxDOUBLE_CLASS 数组：
* MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
* 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 `pa` 为空或不是 mxDOUBLE_CLASS 数组。

#### 示例

请参阅 `matlabroot/extern/examples/refbook` 中的以下示例：
* convec.F
* complexAdd.F

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

`mex -R2018a myMexFile.F`

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexDoubles (Fortran)

### mxSetDoubles (Fortran)

在 mxDOUBLE_CLASS 数组中设置实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetDoubles(pa, dt)
mwPointer pa, dt
```

#### 说明

使用 `mxSetDoubles` 在指定数组中设置 `mxDouble` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxDOUBLE_CLASS` 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 `mxDouble` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 类型返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 mxArray 不是非共享的 `mxDOUBLE_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetDoubles (Fortran)

### mxSetComplexDoubles (Fortran)

在 mxDOUBLE_CLASS 数组中设置复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexDoubles(pa, dt)
mwPointer pa, dt
```

#### 说明

使用 mxSetComplexDoubles 在指定数组中设置 mxComplexDouble 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxDOUBLE_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 mxComplexDouble 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 类型返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxDOUBLE_CLASS 数组，或者数据不是通过 `mxCalloc` 分配时，函数执行失败。如果函数执行失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

## 1 API 参考

```
mex -R2018a myMexFile.F
```

#### 版本历史

于 R2018b 中引入

#### 另请参阅

mxGetComplexDoubles (Fortran)

### mxGetInt16s (Fortran)

mxINT16_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetInt16s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
mwPointer

指向数据中第一个 mxInt16 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT16_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT16_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

`mex -R2018a myMexFile.F`

#### 版本历史

**于 R2018b 中引入**

#### 另请参阅

mxSetInt16s (Fortran)

### mxGetComplexInt16s (Fortran)

mxINT16_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexInt16s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer | 0`

指向数据中第一个 mxComplexInt16 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT16_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT16_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**于 R2018b 中引入**

#### 另请参阅

mxSetComplexInt16s (Fortran)

### mxSetInt16s (Fortran)

设置 mxINT16_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetInt16s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetInt16s 在指定数组中设置 mxInt16 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxINT16_CLASS 数组的指针。

**dt — 数据数组**
mwPointer

指向数据数组中第一个 mxInt16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
integer*4

函数状态，以 integer*4 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT16_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

于 R2018b 中引入

#### 另请参阅

mxGetInt16s (Fortran)

### mxSetComplexInt16s (Fortran)

设置 mxINT16_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexInt16s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexInt16s 在指定数组中设置 mxComplexInt16 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT16_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexInt16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT16_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

于 R2018b 中引入

#### 另请参阅

mxGetComplexInt16s (Fortran)

### mxGetInt32s (Fortran)

mxINT32_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetInt32s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
mwPointer

指向数据中第一个 mxInt32 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT32_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**于 R2018b 中引入**

#### 另请参阅

mxSetInt32s (Fortran)

### mxGetComplexInt32s (Fortran)

mxINT32_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexInt32s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer | 0`

指向数据中第一个 mxComplexInt32 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT32_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**于 R2018b 中引入**

#### 另请参阅

mxSetComplexInt32s (Fortran)

### mxSetInt32s (Fortran)

设置 mxINT32_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetInt32s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetInt32s 在指定数组中设置 mxInt32 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxINT32_CLASS 数组的指针。

**dt — 数据数组**
mwPointer

指向数据数组中第一个 mxInt32 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
integer*4

函数状态，以 integer*4 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT32_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

### mxSetComplexInt32s (Fortran)

设置 mxINT32_CLASS 数组中的复数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxSetComplexInt32s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexInt32s 在指定数组中设置 mxComplexInt32 数据。

所有 mxCreate* 函数都会分配堆空间来存储数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT32_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexInt32 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT32_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexInt32s (Fortran)

### mxGetInt64s (Fortran)

mxINT64_CLASS 数组中的实数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetInt64s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据中第一个 mxInt64 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT64_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxSetInt64s (Fortran)

### mxGetComplexInt64s (Fortran)

mxINT64_CLASS 数组中的复数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetComplexInt64s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer | 0`

指向数据中第一个 mxComplexInt64 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT64_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxSetComplexInt64s (Fortran)

### mxSetInt64s (Fortran)

设置 mxINT64_CLASS 数组中的数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxSetInt64s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetInt64s 设置指定 mxArray 的 mxInt64 数据。

所有 mxCreate* 函数都会分配堆空间来存储数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT64_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxInt64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT64_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetInt64s (Fortran)

### mxSetComplexInt64s (Fortran)

设置 mxINT64_CLASS 数组中的复数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
integer*4 mxSetComplexInt64s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexInt64s 在指定数组中设置 mxComplexInt64 数据。

所有 mxCreate* 函数都会分配堆空间来存储数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT64_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexInt64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxINT64_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数将不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexInt64s (Fortran)

### mxGetInt8s (Fortran)

mxINT8_CLASS 数组中的实数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetInt8s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据中第一个 mxInt8 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT8_CLASS 数组。

#### 示例

请参阅 *matlabroot*/extern/examples/refbook 中的以下示例：

- matsqint8.F

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxSetInt8s (Fortran)

### mxGetComplexInt8s (Fortran)

mxINT8_CLASS 数组中的复数数据元素

#### Fortran 语法

```fortran
#include "fintrf.h"
mwPointer mxGetComplexInt8s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer | 0`

指向数据中第一个 mxComplexInt8 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxINT8_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```fortran
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxSetComplexInt8s (Fortran)

### mxSetInt8s (Fortran)

设置 `mxINT8_CLASS` 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetInt8s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 `mxSetInt8s` 在指定数组中设置 `mxInt8` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxINT8_CLASS` 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 `mxInt8` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 `mxArray` 不是非共享的 `mxINT8_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将失败。如果函数失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetInt8s (Fortran)

### mxSetComplexInt8s (Fortran)

设置 `mxINT8_CLASS` 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexInt8s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 `mxSetComplexInt8s` 在指定数组中设置 `mxComplexInt8` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxINT8_CLASS` 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 `mxComplexInt8` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 `mxArray` 不是非共享的 `mxINT8_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将失败。如果函数失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexInt8s (Fortran)

### mxGetSingles (Fortran)

`mxSINGLE_CLASS` 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetSingles(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxSINGLE_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer` | 0

指向数据的第一个 `mxSingle` 元素的指针。如果 `pa` 为 0，则函数返回 0。

如果 `mxArray` 不是 `mxSINGLE_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 `pa` 为空或不是 `mxSINGLE_CLASS` 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetSingles (Fortran)

### mxGetComplexSingles (Fortran)

`mxSINGLE_CLASS` 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexSingles(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxSINGLE_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer` | 0

指向数据的第一个 `mxComplexSingle` 元素的指针。如果 `pa` 为 0，则函数返回 0。

如果 `mxArray` 不是 `mxSINGLE_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 `pa` 为空或不是 `mxSINGLE_CLASS` 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexSingles (Fortran)

### mxSetSingles (Fortran)

设置 `mxSINGLE_CLASS` 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetSingles(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 `mxSetSingles` 在指定数组中设置 `mxSingle` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxSINGLE_CLASS` 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 `mxSingle` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 `mxArray` 不是非共享的 `mxSINGLE_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将失败。如果函数失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetSingles (Fortran)

### mxSetComplexSingles (Fortran)

设置 `mxSINGLE_CLASS` 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexSingles(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 `mxSetComplexSingles` 在指定数组中设置 `mxComplexSingle` 数据。

所有 `mxCreate*` 函数都会分配堆空间来保存数据。因此，通常不会使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxSINGLE_CLASS` 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组的第一个 `mxComplexSingle` 元素的指针。`dt` 必须由 `mxCalloc` 或 `mxMalloc` 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 `pa` 为 0，则函数返回 0。

当 `mxArray` 不是非共享的 `mxSINGLE_CLASS` 数组，或者数据不是通过 `mxCalloc` 分配时，函数将失败。如果函数失败，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexSingles (Fortran)

### mxGetUint16s (Fortran)

`mxUINT16_CLASS` 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetUint16s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 `mxUINT16_CLASS` 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据的第一个 `mxUint16` 元素的指针。如果 `pa` 为 0，则函数返回 0。

如果 `mxArray` 不是 `mxUINT16_CLASS` 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 `pa` 为空或不是 `mxUINT16_CLASS` 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 `myMexFile.F`，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

`mxSetUint16s`

### mxGetComplexUint16s (Fortran)

mxUINT16_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexUint16s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxUINT16_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
mwPointer | 0

指向数据中第一个 mxComplexUint16 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT16_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT16_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexUint16s (Fortran)

### mxSetUint16s (Fortran)

设置 mxUINT16_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetUint16s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetUint16s 在指定数组中设置 mxUint16 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT16_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxUint16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT16_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetUint16s (Fortran)

### mxSetComplexUint16s (Fortran)

设置 mxUINT16_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexUint16s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexUint16s 在指定数组中设置 mxComplexUint16 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT16_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexUint16 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT16_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexUint16s (Fortran)

### mxGetUint32s (Fortran)

mxUINT32_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetUint32s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxUINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
mwPointer

指向数据中第一个 mxUint32 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT32_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetUint32s | mxGetComplexUint32s

### mxGetComplexUint32s (Fortran)

mxUINT32_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexUint32s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxUINT32_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
mwPointer | 0

指向数据中第一个 mxComplexUint32 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT32_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT32_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexUint32s (Fortran)

### mxSetUint32s (Fortran)

设置 mxUINT32_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetUint32s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetUint32s 在指定数组中设置 mxUint32 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT32_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxUint32 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT32_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetUint32s (Fortran)

### mxSetComplexUint32s (Fortran)

设置 mxUINT32_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexUint32s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexUint32s 在指定的 mxArray 中设置 mxUint32 数据。

所有 mxCreate* 函数都分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用此函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
mwPointer

指向 mxUINT32_CLASS 数组的指针。

**dt — 数据数组**
mwPointer

指向数据数组中第一个 mxComplexUint32 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
integer*4

函数状态，以 integer*4 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT32_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexUint32s (Fortran)

### mxGetUint64s (Fortran)

mxUINT64_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetUint64s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据中第一个 mxUint64 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT64_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetUint64s

### mxGetComplexUint64s (Fortran)

mxUINT64_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexUint64s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT64_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer` | 0

指向数据中第一个 mxComplexUint64 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT64_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT64_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexUint64s (Fortran)

### mxSetUint64s (Fortran)

设置 mxUINT64_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetUint64s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetUint64s 在指定数组中设置 mxUint64 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT64_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxUint64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT64_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxGetUint64s (Fortran)

### mxSetComplexUint64s (Fortran)

设置 mxUINT64_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexUint64s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexUint64s 在指定数组中设置复数 mxComplexUint64 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT64_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexUint64 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT64_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxGetComplexUint64s (Fortran)

### mxGetUint8s (Fortran)

mxUINT8_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetUint8s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer`

指向数据中第一个 mxUint8 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT8_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetUint8s

### mxGetComplexUint8s (Fortran)

mxUINT8_CLASS 数组中的复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
mwPointer mxGetComplexUint8s(pa)
mwPointer pa
```

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT8_CLASS 数组的指针。

#### 输出参数

**dt — 数据数组**
`mwPointer` | 0

指向数据中第一个 mxComplexUint8 元素的指针。如果 pa 为 0，则函数返回 0。

如果 mxArray 不是 mxUINT8_CLASS 数组：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。返回值 0 表示 pa 为空或不是 mxUINT8_CLASS 数组。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxSetComplexUint8s (Fortran)

### mxSetUint8s (Fortran)

设置 mxUINT8_CLASS 数组中的实数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetUint8s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetUint8s 在指定数组中设置 mxUint8 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不使用此函数来初始化数组的元素。而是调用该函数用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT8_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxUint8 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是非共享的 mxUINT8_CLASS 数组，或者数据未使用 mxCalloc 分配时，函数不成功。如果函数不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

**在 R2018b 中引入**

#### 另请参阅

mxGetUint8s (Fortran)

### mxSetComplexUint8s (Fortran)

在 mxUINT8_CLASS 数组中设置复数数据元素

#### Fortran 语法

```
#include "fintrf.h"
integer*4 mxSetComplexUint8s(pa, dt)
mwPointer pa, dt
```

#### 描述

使用 mxSetComplexUint8s 在指定数组中设置 mxComplexUint8 数据。

所有 mxCreate* 函数都会分配堆空间来保存数据。因此，通常不需要使用此函数来初始化数组的元素。而是调用此函数，用新值替换现有值。

#### 输入参数

**pa — MATLAB 数组**
`mwPointer`

指向 mxUINT8_CLASS 数组的指针。

**dt — 数据数组**
`mwPointer`

指向数据数组中第一个 mxComplexUint8 元素的指针。dt 必须由 mxCalloc 或 mxMalloc 函数分配。

#### 输出参数

**status — 函数状态**
`integer*4`

函数状态，以 `integer*4` 形式返回。如果成功，则函数返回 1。

如果 pa 为 0，则函数返回 0。

当 mxArray 不是未共享的 mxUINT8_CLASS 数组，或者数据不是通过 mxCalloc 分配时，函数执行不成功。如果函数执行不成功，则：

- MEX 文件 — 函数终止 MEX 文件并将控制权返回给 MATLAB 提示符。
- 独立（非 MEX 文件）应用程序 — 函数返回 0。

#### API 版本

此函数在交错复数 API 中可用。要使用此函数构建 myMexFile.F，请输入：

```
mex -R2018a myMexFile.F
```

#### 版本历史

在 R2018b 中引入

#### 另请参阅

mxGetComplexUint8s (Fortran)