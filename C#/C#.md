***静态绑定***：编译器找到对应匹配的方法

## 富客户端

即用户必须下载并安装到电脑或移动设备上的程序

## 瘦客户端

例如网站

## MvC (Model-View-Controller)

## WPF (Windows Presentation Foundation)

## UWP（Universal Windows Platform)

## ADO.NET

`ADO (ActiveX Data Object)`

- 提供者层（Provider Layer)：提供者模型定义了对数据库提供者进行底层访问的通用类和接口。
- DataSet 模型：数据的结构化缓存。

## ORM（object relational mappers)

自动将对象（基于用户定义的类）映射到数据库的记录行。

## EF Core（Entity Framework Core)

## WCF（Windows Communication Foundation)
`分布式系统技术`

- 在服务器端，可以指定远程客户端应用程序能够调用的方法
- 在客户端，可以指定或推断将要调用的服务器方法的签名
- 在服务器和客户端，都可以选择一种传输和通信协议（在WCF 中，这是通过使用绑定实现的）
- 客户端和服务器建立连接
- 客户端调用远程方法，并在服务器上透明地执行

## SOAP (简单对象访问协议，Simple Object Access Protocol)

## Web API

`概要`:Web API 运行于 ASP.Net/ASP.NET Core 之上，在架构上和 Microsoft 的 MVC API 相似，只不过 Web API 不是为生产 Web 页面，而是为提供服务和数据进行设计的。

#### 创建字符串

```C#
// 创建一个重复的字符序列
Console.WriteLine(new string('*', 10));// **********

// 从 char 数组来构造一个字符串
char[] ca = "Hello World".ToCharArray();
string s = new string (ca);
Console.WriteLine(s);// Hello World
```

#### 字符串处理

`Substring`：提取部份字符串

`insert`：插入一些字符

`Remove`：删除一些字符

`PadLeft 和 PadRight`：用特定的字符（如果未指定则使用空格）将字符串填充为指定的长度

`TrimStart 和 TrimEnd`：从字符串的开始或结尾删除指定的字符

`Trim`：从开始和结尾执行删除操作

`Replace`：替换字符串中所有（费重叠的）特定字符或子字符串；

#### 序列比较与文化相关的字符串比较

`序列比较（ordinal)`：直接将字符串解析为数字（按照它们的 Unicode 字符数值）

`文化相关的比较`：参照特定的字母表来解析字符

### StringBulider

### string.CompareOrdinal

`CompareOrdinal` 是 C# 中用于比较两个字符串的方法。它的核心特点是：**基于字符的 ASCII 码值（或 Unicode 码点）进行逐字符比较，完全忽略语言、区域设置（Culture）和大小写。**

#### **语法：**

```
int result = string.CompareOrdinal(string strA, string strB);
```

#### **返回值：**

- **小于 0**：`strA` 在字典序中小于 `strB`。
- **等于 0**：`strA` 和 `strB` 完全相同。
- **大于 0**：`strA` 在字典序中大于 `strB`。



### 文本编码和 Unicode

`ASCII`：只是 Unicode 字符集的前 128 个字符

`Unicode`：约一百万个字符的地址空间

`文本编码（text encoding)`：将字符从器数字代码点映射到二进制表示的方法



***BMP (基本多文种平面 Basic Multilingual Plane)***：包括了 84 种世界范围内的语言，并含有超过 30 000 个汉字字符。只有一些古代语言、乐谱符号和生僻汉字字符不包含在内。



### TimeSpan

表示一段时间间隔或是一天内的时间

### DateTime 和 DateTimeOffset

表示日期或事件的不可变结构体

UTC (现代的格林尼治时间)

Update-Database

# 多线程

`概念`：程序同时执行代码的机制称为多线程

线程是抢占式的

# 线程

线程是一个可以独立执行的执行路径。

## 使用场景

需要长期运行、独立、后台、不归还线程池的线程

## 特定

- 独立线程，不进入线程池
- 不自动释放，一直运行
- 开销大（约 1MB 栈内存 + 系统资源）
- 适合长期运行
- 不适合临时任务

# 线程池

每当启动一个线程时，都需要一定的时间（几百毫秒）来创建新的局部变量栈。而线程池通过预先创建一个可回收线程的池子来降低这个开销。线程池对开发高性能的并行程序和细粒度的并发都是非常必要的。它可以支持运行一些短暂的操作而不会受到线程启动开销的影响。

## 特点

1. 线程复用：不用每次都创建/销毁，大大提升性能
2. 资源消耗低：创建一个 Thread 约 1MB 内存。线程池用现成线程，几乎无开销
3. 系统自动管理：自动调节数量、避免 CPU 爆炸
4. 简单易用：Task.Run/async/await 全部基于线程池

## ConfigureAwait

`ConfigureAwait` 是 `Task` 类的方法，用于控制 `await` 之后的代码**在哪个线程上继续执行**。

```C#
// 默认会尝试回到 await 之前的"同步上下文"继续执行
await SomeAsyncMethod();

// 不捕获上下文，await 之后可以在任意线程池线程上继续执行
await SomeAsyncMethod().ConfigureAwait(false);
```



# 任务

它代表了一个并发操作，而该操作并不一定依赖线程来完成。

## 使用场景

临时任务、短时任务、计算任务、不长期占用

## 特点

- 来自线程池

- 用完自动归还线程池

- 非常轻量

- 系统自动管理、自动复用

- 支持 async/await 

- 代码简洁

  

# 同步操作与异步操作

**同步操作**：先完成其工作再返回调用者

**异步操作**：大部分工作则是再返回给调用者之后才完成

# 延续

`概念`：延续会告知任务在完成之后继续执行后续的操作。延续通常由一个回调方法实现，该方法会在操作完成之后执行。

# IDisposable

`IDisposable` 是 .NET 中用于**显式释放非托管资源**（如文件句柄、数据库连接、网络套接字、GDI 对象、COM 组件等）的核心接口。正确使用它能防止内存泄漏、资源耗尽和系统不稳定。

- **托管资源**（如普通对象、数组）由 **垃圾回收器 (GC)** 自动管理。
- 非托管资源（操作系统级别的资源）GC 无法自动释放！
  - 例如：打开的文件、数据库连接、窗口句柄、TCP 连接、未托管内存等。
- 如果不手动释放，会导致：
  - 文件被锁住无法删除
  - 数据库连接池耗尽
  - 内存泄漏（非托管内存）
  - 系统资源枯竭

> ✅ `IDisposable` 的核心目的：**确保非托管资源被及时、可靠地释放**。

# 流式接口和非流式接口

`概念`：流式接口和非流式接口主要区别在于数据传输和处理的方法。

`流式接口`：适用于实时数据传输和逐步处理的场景

1. 数据以连续的小块形式传输
2. 数据在生成后立即发送，客户端可以逐步接收和处理
3. 实时传输，低延迟，数据可以在传输过程中处理

`非流式接口`：适用于数据整体传输和处理的场景

1. 数据作为一个整体进行传输
2. 数据在准备完成后才开始传输，客户端在接收全部数据后才处理
3. 可能会有较高的初始延迟，数据处理开始时需要等待传输完成

# 序列化

`序列化`：是将内存中的对象或者对象图（一组相互引用的对象）拉平为一个可以保存或进行传输的字节流，或者 XML 节点。

`反序列化`：把数据流重新构造成内存中的一个对象或者对象图。

# 委托

`概念`：委托是一种知道如何调用方法的对象。

## 委托实例

委托实例字面上是调用者的代理：调用者调用委托，而委托调用目标方法。这种间接调用的方式可以将调用者和目标方法解耦。

# 事件

`概念`：事件是一种使用有限的委托功能实现广播者/订阅者模型的结构。

使用事件的主要目的在于保证订阅者之间不互相影响。

# 委托和事件的区别

委托 = 可以被随便调用、赋值、覆盖的”函数指针“

事件 = 加了安全锁、只能 += / -=、不能外部触发的”委托封装“

# 反射

`概念`：在运行时检查并使用元数据和编译代码的操作称为反射

`用途`：

1. 动态创建对象
2. 动态获取/修改属性/字段值
3. 动态调用方法
4. 读取特性

# Array类

Array 类是所有一维和多维数组的隐式基类，它是实现标准集合接口的最基本类型之一。

## 特点

- 固定长度，一旦创建不能变
- 连续内存，访问最快
- 类型安全
- 只能用 [] 访问
- 适合：长度固定、高性能、大量数据

# List

## 特点

- 动态长度，自动扩容
- 底层本质是 T[]
- 提供 Add / Remove / Find / Foreach 等方法
- 比数组好用、灵活
- 适合：日常开发 90% 场景



# 字典

字典是一种集合，其包含的元素均为键值对。字典通常用于查找或用作排序列表。

## 底层原理

Dictionary = 哈希表（Hash Table）

通过 哈希函数 把 key 转成小标，实现 O（1）查找。

**底层结构**

- 一个 哈希桶数组 （bucket）
- 一个 碰撞链表（解决哈希冲突）
- 一个 entries 数组 存实际数据

**工作流程**

1. 对 Key 计算 Hash Code
2. 取模得到 桶索引
3. 找到对应位置
4. 如果冲突，用 链表 串起来

**特点**

- 查找超快 O（1）
- 插入删除快
- 无序
- 键不能重复

## ConcurrentDictionary

使用场景：多线程同时读写集合时

## 哈希字典

它就像是一个**带标签的储物柜**。你拿一个“钥匙（Key）”，就能瞬间打开柜子拿到“物品（Value）”。比如：拿“设备编号”作为 Key，瞬间拿到“工位信息”作为 Value。

```C#
// 创建一个字典：Key是设备名(string)，Value是工位信息(string)
var workPositions = new Dictionary<string, string>();

// 1. 存入数据
workPositions["AGV-01"] = "Site-A";
workPositions["AGV-02"] = "Site-B";

// 2. 安全取出数据（推荐用法）
if (workPositions.TryGetValue("AGV-01", out var siteName))
{
    Console.WriteLine($"AGV-01 的工位是: {siteName}"); // 输出 Site-A
}
else
{
    Console.WriteLine("未找到该设备！");
}

// 3. 检查是否存在
bool hasAgv03 = workPositions.ContainsKey("AGV-03"); // 输出 False
```

---

# 哈希集

底层使用了**哈希表（Hash Table）**数据结构。

简单来说，哈希表就像是一个**超级智能的储物柜**，不管里面存了 10 个物品还是 100 万个物品，你找任何一个物品都只需要**一瞬间**（时间复杂度为 O(1)）。

```C#
var busyPoints = new HashSet<string>();

busyPoints.Add("A-01"); // 添加
busyPoints.Add("A-01"); // 再次添加，会被自动忽略，因为不允许重复
busyPoints.Add("B-02");

Console.WriteLine(busyPoints.Count); // 输出 2

bool isBusy = busyPoints.Contains("A-01"); // 瞬间判断 A-01 是否在里面，输出 True
```

---

# 全局异常捕获

### 1.**AppDomain.CurrentDomain.UnhandledException**

捕获 **所有线程** 的异常，终极兜底。

### 2.TaskScheduler.UnobservedTaskException**

捕获 **异步 Task 未观察的异常**（最容易闪退）

```C#
using System;
using System.Threading.Tasks;

public static class GlobalExceptionHandler
{
    public static void Register()
    {
        // 1. 捕获所有线程异常（终极兜底）
        AppDomain.CurrentDomain.UnhandledException += (sender, e) =>
        {
            Exception ex = e.ExceptionObject as Exception;
            HandleException(ex, "AppDomain Unhandled Exception");
        };

        // 2. 捕获异步 Task 未观察异常
        TaskScheduler.UnobservedTaskException += (sender, e) =>
        {
            Exception ex = e.Exception;
            HandleException(ex, "Task Unobserved Exception");
            e.SetObserved(); // 标记异常已处理，不闪退
        };
    }

    // 统一处理异常：记录日志 + 保存 + 安全退出
    private static void HandleException(Exception ex, string type)
    {
        try
        {
            string log = $"==================== 异常 ====================\r\n" +
                         $"类型：{type}\r\n" +
                         $"时间：{DateTime.Now:yyyy-MM-dd HH:mm:ss}\r\n" +
                         $"异常：{ex.Message}\r\n" +
                         $"堆栈：{ex.StackTrace}\r\n" +
                         $"==============================================\r\n\r\n";

            // 保存日志
            string path = AppDomain.CurrentDomain.BaseDirectory + "ErrorLog.txt";
            System.IO.File.AppendAllText(path, log);
        }
        catch
        {
            // 日志写入失败也不能再抛异常
        }

        // 这里可以做：
        // 关闭CAN
        // 停止电机
        // 保存配置
        // 弹窗提示
    }
}
```

# null 合并运算符：??

左值 ?? 右值：如果左值不为null,则为左值；反之为右值

```c#
// 示例
int x = null
int y = x ?? 5;
Console.Write(y);// 5
```

---

# null 条件运算符：?.

左值 ?. 成员或方法：当运算符的左侧为null的时候，该表达式的运算结果也是null而不会抛出NullReferenceException异常。

```C#
// 示例
System.Text.StringBuilder sb = null;
string s = sb?.ToString();
Console.Write(s);// null
```

---

# 空值宽容忍运算符：!

`!` 被称为**空值宽容运算符（Null-forgiving operator）**，也叫**空值抑制运算符（Null-suppression operator）**。

它的作用是**“告诉编译器：我向你保证这个变量绝对不是 null，请你不要再给我报警告了”**。

它**仅仅**在编译阶段起作用，它**不会**在运行时改变变量的值，也**不会**自动帮你处理 null。如果运行时这个变量真的是 null，程序依然会抛出 `NullReferenceException`（空引用异常）。

```C#
string? name = GetName(); // 假设可能返回 null

// ❌ 编译器警告：name 可能为 null，不能直接调用 .Length
int length = name.Length; 

// ✅ 使用 ! 告诉编译器：我保证 name 有值
int length = name!.Length; 
```

---

# 属性模式**（Property Pattern）**

模式匹配就是一种更优雅、更强大的 `if-else` 或 `switch-case` 写法。它允许你根据数据的“形状”或“内容”来执行不同的逻辑，而不仅仅是判断相等。

属性模式允许你直接检查一个对象的属性值，而无需先判断对象是否为 `null`。

#### **基本语法**

```
object is { PropertyName: value }
```

#### **核心优势**

- **原子性检查**：它在一个步骤中同时完成了“非空检查”和“属性值检查”。
- **代码简洁**：避免了 `if (obj != null && obj.Property == value)` 这样的冗长写法。

#### **示例**

假设我们有一个表示学生的类：

```C#
public class Student
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string Grade { get; set; }
}
```

**传统写法：**

```C#
Student student = GetStudent();
if (student != null && student.Age >= 18 && student.Grade == "A")
{
    Console.WriteLine("这是一名成年的优等生。");
}
```

**使用属性模式的写法：**

```C#
Student student = GetStudent();
if (student is { Age: >= 18, Grade: "A" })
{
    Console.WriteLine("这是一名成年的优等生。");
}
```

你看，`is { Age: >= 18, Grade: "A" }` 这一行代码清晰地表达了我们的意图：我们关心的是一个 `Age` 大于等于 18 且 `Grade` 为 "A" 的 `Student` 对象。如果 `student` 为 `null`，这个判断会直接返回 `false`，非常安全。

#### **语法**

```
object is { Property: value } variableName
```

#### **示例**

```C#
if (student is { Age: >= 18, Grade: "A" } adultTopStudent)
{
    // 模式匹配成功，student 对象被赋值给了 adultTopStudent 变量
    // 我们可以直接使用这个新变量，无需再进行类型转换或空值检查
    Console.WriteLine($"{adultTopStudent.Name} 是一名成年的优等生，可以参加竞赛。");
}
```

# 关系模式**(Relational Pattern)**

你可能注意到了 `>= 18` 和 `> 8` 这样的写法，这叫**关系模式**。它允许你在模式中使用比较运算符。

- **支持的运算符**：`<`, `<=`, `>`, `>=`
- **用法**：通常和属性模式、常量模式等结合使用。

**示例：**

```C#
if (student is { Age: >= 18 and <= 65 }) // 检查年龄是否在18到65之间
{
    Console.WriteLine("这是一名适龄工作者。");
}
```

# 常量模式**(Constant Pattern)**

检查对象是否等于某个常量值。

```C#
object obj = "hello";
if (obj is "hello") // 检查 obj 是否等于字符串 "hello"
{
    Console.WriteLine("是 hello！");
}
```

# **类型模式 (Type Pattern)**

检查对象是否为某个类型，并将其转换为该类型。

```C#
object obj = new Student();
if (obj is Student s) // 检查 obj 是否为 Student 类型，如果是，则转换为 Student 并赋值给 s
{
    Console.WriteLine($"学生姓名是：{s.Name}");
}
```

# **逻辑模式 (Logical Patterns)**

使用 `not`, `and`, `or` 关键字来组合多个模式。

```C#
// 使用 not 模式
if (student is not null) 
{
    Console.WriteLine("学生对象不为空。");
}

// 使用 and 模式 (C# 9.0+)
if (student is { Age: >= 18 } and { Grade: "A" })
{
    Console.WriteLine("成年且为优等生。");
}

// 使用 or 模式 (C# 9.0+)
if (student is { Grade: "A" } or { Grade: "B" })
{
    Console.WriteLine("是优等生或良等生。");
}
```

---

# Substring

- ***Substring(int startIndex)***：从*startIndex*位置开始截取直到字符串的末尾。

- ***Substring(int startIndex, int length)***：从*startIndex*位置开始截取，长度为*length*的子字符串。

  ```C#
  string original = "Hello, World!";
  string result;
  // 从第一个字符开始，截取5个字符
  result = original.Substring(0, 5); // 结果: "Hello"
  Console.WriteLine(result);
  // 从第8个字符开始截取到字符串的末尾
  result = original.Substring(7); // 结果: "World!"
  Console.WriteLine(result);
  ```

---

# 装箱和拆箱

`装箱`：将值类型实例转换为引用类型实例的行为。

`拆箱`：将引用类型实例转换成原始的值类型实例的行为。

# 值类型和引用类型

`值类型`：包含大多数的内置类型（具体包括所有数值类型、char 类型和 bool 类型）以及自定的 struct 类型和 enum 类型。

`引用类型`：包含所有的类、数组、委托和接口类型。（这其中包括了预定义的 string 类型。）

值类型和引用类型的区别：是否含有对象头；值类型声明在栈上，引用类型声明在堆上。                               

# 散列表

即一些使用键来存储和获取元素的集合。

# 协变

假定 A 可以转换为 B，如果 X\<A> 可以转换为 X\<B> 那么称 X 有一个协变类型参数。

# LINQ 查询

LINQ 是 Language Integrated Query 的缩写，它可以视为一组语言和框架特性的集合。

`Take`：输出前 X 个元素，而丢弃其他元素

`Skip`：跳过集合中的前 X 个元素而输出剩余的元素

`Reverse`：将集合中的所有元素反转

`into`：可以在映射之后 “继续” 执行后续查询（into 关键字只能够出现在 select 和 group 子句之后）

`let`：可以在查询中定义一个新的变量，这个新的变量能够和范围变量并存

`Where`：返回输入序列中满足给定断言的那些元素





# LINQ to SQL（L2S）



# Entity data Model （EDM)



# 对象服务（Object Services)

**概念**：能够对该概念模型进行查询和更新操作的类型统称为对象服务



# 表达式树

`表达式树`是一个微型的代码 DOM（文档结构模型）。树中的每一个节点都代表了 System.Linq.Expression 命名空间下的一个类型。



# 文档对象模型（document object model 或 DOM）

`概念`：使用集合属性来存储子内容，用一棵对象树来完整地表示整个文档



# XML DOM（X-DOM）

![](D:\Project\Knowledge-Burger\Picture\C#\X-DOM 核心类型.png)

# IO 密集

`概念`：如果一个操作的绝大部分时间都在等待事件的发生（网络请求、数据库、文件读写），则称为 I/O 密集



# 计算密集

`概念`：如果操作的大部分时间都用于执行大量的 CPU 操作，则称为计算密集



# 信号发送

`概念`：有时一个线程需要等待来自其他线程的通知，即所谓的信号发送（signaling



# PipeStream

`匿名管道（速度更快）`：支持在同一个计算机中的父进程和子进程之间进行单向通信

`命名管道（更加灵活）`：允许同一台计算机的任意两个进程之间，或者不同计算机（使用 Windows 网络）的两个进程间进行双向同通信



# 等待

await 关键字可以简便地附加延续。

async 修饰符会知识编译器将 await 作为一个关键字而非标识符来避免二义性。其只支持返回类型为 void 以及 Task 或 Task\<TResult>的方法。

**async/await 是语法糖，底层由编译器生成状态机，实现 “看似同步、实则异步” 的非阻塞代码。**

**执行流程**

1. 遇到 `await`
2. **当前线程立即返回，不阻塞**
3. 后台执行异步操作（IO / 网络 / 延时等）
4. 操作完成后
5. **自动切回原来的上下文（UI 线程 / 调用线程）**
6. 继续执行后面代码

**关键点**

- **不会阻塞线程**
- **不卡界面**
- **代码像同步一样好读**
- **底层是 Task + 状态机**

# 排他锁

## lock语句

每一次只能有一个线程锁定同步对象，而其他线程则被阻塞，直至锁释放。

## Mutex

Mutex 和 C# 的 lock 类似，但是它可以支持多个进程。换言之，Mutex 不但可以用于应用程序范围，还可以用于计算机范围。在非竞争的情况下获得或者释放 Mutex 需要大约一微秒的时间，大概比 lock 要慢 20 倍。

Mutex 类的 WaitOne 方法将获得该锁，ReleaseMutex 方法将释放该锁。Mutex 只能在获得锁的线程中释放锁。

# 非排他锁

## 信号量

控制最多 N 个线程同时进入，不是独占锁，是限流。

```c#
SemaphoreSlim sem = new SemaphoreSlim(3); // 最多3个线程
```

# 死锁

两个线程互相等待对方占用的资源就会使双方都无法继续执行，从而形成死锁。

# CRUD

CRUD 是四个英文单词的缩写：**C**reate（创建）、**R**ead（读取）、**U**pdate（更新）、**D**elete（删除）。

# IsLetter

`IsLetter` 是 C# 中一个非常实用的**字符检查方法**，用于判断一个字符是否为 Unicode 字母。

```C#
char c = 'A';
bool result = char.IsLetter(c);  // result = true
```

# Guid

GUID（Globally Unique Identifier，全局唯一标识符）在 C# 中对应的数据类型是 `Guid`。

它是一个 128 位的整数（.NET 中对应 `System.Guid` 结构体），主要用来**在全世界范围内唯一地标识信息**。你可以把它理解为给数据生成一个绝对不会重复的“身份证号”。

```C#
// 1. 生成一个新的 Guid
Guid myGuid = Guid.NewGuid();
Console.WriteLine(myGuid); 
// 输出示例: 3fa25e67-bb1e-4a2c-8e0d-1a2b3c4d5e6f

// 2. Guid 也可以转换为字符串使用
string guidString = myGuid.ToString();
// 结果: "3fa25e67-bb1e-4a2c-8e0d-1a2b3c4d5e6f"
```

# StringComparison

| 枚举成员                     | 比较规则                       | 说明                                                         |
| ---------------------------- | ------------------------------ | ------------------------------------------------------------ |
| `CurrentCulture`             | 文化敏感，区分大小写           | 使用当前线程的文化信息（如中文、英文）进行比较。适合面向用户的、需要按自然语言习惯排序的场景。 |
| `CurrentCultureIgnoreCase`   | 文化敏感，不区分大小写         | 同上，但忽略大小写差异。                                     |
| `InvariantCulture`           | 文化敏感（固定），区分大小写   | 使用一种与语言文化无关的固定规则进行比较。它不随用户系统设置改变，适合需要稳定排序的场景。 |
| `InvariantCultureIgnoreCase` | 文化敏感（固定），不区分大小写 | 同上，但忽略大小写。                                         |
| `Ordinal`                    | 二进制（序号），区分大小写     | 最常用。直接基于字符的 Unicode 编码值进行比较。速度快，结果稳定。 |
| `OrdinalIgnoreCase`          | 二进制（序号），不区分大小写   | 最常用。基于 Unicode 编码比较，但会将小写字母视为与其大写形式相等。 |

# Trim

`Trim()` 是 C# 中非常常用的一个字符串处理方法，它的核心作用就是**“修剪”**——把字符串**开头和结尾**的多余内容去掉，并返回一个全新的字符串。

当你不传任何参数直接调用 `.Trim()` 时，它会移除字符串开头和结尾的所有**空白字符**（包括普通的空格、制表符 `\t`、换行符 `\n`、回车符 `\r` 等）。

- **作用前**：`"  Station1  "` （前后都有空格）
- **作用后**：`"Station1"` （干干净净）
- **应用场景**：处理用户输入、读取文件/串口/网络传输的原始数据时，防止因为多余的空格导致字符串比对失败。

# FromQuery

`[FromQuery]` 是 ASP.NET Core 中一个非常常用的特性（Attribute）。它的核心作用是**告诉框架，从 HTTP 请求的 URL 查询字符串（即 `?` 后面的部分）中提取数据，并自动绑定到控制器的参数上**。

结合你正在开发的 AGV 调度系统项目，`[FromQuery]` 是 ASP.NET Core 中一个非常常用的特性（Attribute）。它的核心作用是**告诉框架，从 HTTP 请求的 URL 查询字符串（即 `?` 后面的部分）中提取数据，并自动绑定到控制器的参数上**。

### **🎯 核心作用与适用场景**

在 RESTful API 设计中，`[FromQuery]` 通常用于 **GET 请求**，适合传递一些轻量级的参数。在你的 AGV 系统中，以下场景非常适合使用它：

- **分页与筛选**：比如获取任务列表时，传递页码、每页数量。
- **状态过滤**：比如只查询“执行中”或“待处理”的 AGV 任务。
- **简单查询条件**：比如根据特定的楼层号或 AGV 编号查询信息。

### **💻 基础用法示例**

假设你有一个获取 AGV 任务列表的接口，前端需要传递 `page`（页码）、`pageSize`（每页条数）和 `status`（任务状态）：

**前端请求的 URL 可能是这样的：**
`/api/agvtasks?page=1&pageSize=20&status=执行中`

**后端 Controller 的写法：**

```C#
[HttpGet("api/agvtasks")]
public IActionResult GetAgvTasks(
    [FromQuery] int page = 1, 
    [FromQuery] int pageSize = 20, 
    [FromQuery] string status = "")
{
    // ASP.NET Core 会自动把 URL 里的 page, pageSize, status 赋值给这三个参数
    // 你的业务逻辑...
    return Ok();
}
```

---

# 局部函数**（Local Functions）**

**局部函数（Local Functions）**是 C# 7.0 引入的一个非常实用的特性。简单来说，它允许你**在一个方法内部定义另一个方法**。

你可以把它理解为“私有方法的私有方法”。它的主要目的是：**将一段只在当前方法中使用的复杂逻辑封装起来，从而保持主流程代码的清爽和易读。**

### **局部函数的三大核心特性**

1. **作用域封闭**：外部类或其他方法无法调用它，它只能在定义它的那个方法内部使用。
2. **直接捕获外部变量**：它可以**直接访问和修改**父方法中的局部变量，而不需要像普通方法那样通过参数传递。
3. **支持异步和迭代器**：局部函数同样可以使用 `async/await` 或 `yield return`。

#### **示例 1：最基础的用法（捕获外部变量）**

这是局部函数最强大的地方。注意看 `CalculateTax` 是如何直接使用父方法的 `basePrice` 变量的。

```C#
public void PrintOrderDetails(double basePrice, int quantity)
{
    // 1. 定义局部函数：直接捕获了外部的 basePrice 变量，无需作为参数传入
    double CalculateTotal()
    {
        double taxRate = 0.13;
        return basePrice * quantity * (1 + taxRate); // 直接使用 basePrice
    }

    // 2. 调用局部函数
    double total = CalculateTotal();
    Console.WriteLine($"订单总价为: {total}");
}
```

#### **示例 2：替代复杂的 Lambda 表达式**

当你的逻辑只有一两行时，用 Lambda 表达式（如 `Func<>`）很优雅。但如果逻辑很复杂，Lambda 会变得难以阅读，这时候局部函数就是最佳替代品。

```C#
public void ProcessData(List<int> numbers)
{
    // 传统 Lambda 写法（逻辑复杂时很丑）
    // var result = numbers.Where(n => { 
    //     // 几十行复杂的判断逻辑... 
    //     return true; 
    // }).ToList();

    // 局部函数写法（清晰、可维护）
    bool IsComplexValid(int n)
    {
        if (n < 0) return false;
        if (n % 2 == 0 && n > 100) return true;
        // ... 其他复杂业务逻辑
        return true;
    }

    // 主流程依然非常清爽
    var validNumbers = numbers.Where(IsComplexValid).ToList();
}
```

#### **示例 3：结合异步 (Async) 与 异常处理**

在后台任务或需要特定异常处理时，局部函数非常有用。

```C#
public async Task SyncDataAsync()
{
    // 定义一个局部的异步重试机制
    async Task<T> SafeFetchAsync<T>(Func<Task<T>> fetchFunc, string operationName)
    {
        for (int i = 0; i < 3; i++)
        {
            try
            {
                return await fetchFunc();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"{operationName} 失败，重试中... {ex.Message}");
                await Task.Delay(1000);
            }
        }
        throw new Exception($"{operationName} 彻底失败！");
    }

    // 主流程：像调用普通方法一样调用它
    var user = await SafeFetchAsync(() => GetUserFromDbAsync(), "获取用户");
    var config = await SafeFetchAsync(() => GetConfigFromApiAsync(), "获取配置");
}
```

#### **示例 4：结合 yield return (迭代器)**

当你需要生成一个序列，但又不想暴露给外部时。

```C#
public IEnumerable<int> GetEvenNumbers(int max)
{
    // 局部迭代器函数
    IEnumerable<int> Generate()
    {
        for (int i = 0; i <= max; i++)
        {
            if (i % 2 == 0) yield return i;
        }
    }

    return Generate();
}
```

如果你发现一段代码**只在当前方法里用了一次**，且把它抽成私有方法会导致你需要传递一堆参数，那么**局部函数**绝对是你的最佳选择！

# **索引器初始化器（Indexer Initializer）**

它是 C# 6.0 引入的语法糖，专门用来在创建集合（如 `Dictionary`）时，**直接通过 Key 来初始化 Value**，让代码看起来更像一张直观的“映射表”。

### **语法拆解**

```C#
// 这种写法：
[Key] = Value

// 完全等价于传统的写法：
dictionary.Add(Key, Value);
```

在你的代码中：

```c#
// 使用索引器初始化器（简洁、直观）
[RcsTaskFeedbackMethodNames.RetreatPreparePosition2] = new byte[] { 0x39 }

// 如果用老式写法，则是这样：
PrefixByMethod.Add(RcsTaskFeedbackMethodNames.RetreatPreparePosition2, new byte[] { 0x39 });
```

# 异常

`UserFriendlyException` 是 **ABP 框架**（ASP.NET Boilerplate / ABP Framework）中预定义的一种**业务异常类**，用于向最终用户返回**可读的、友好的错误提示信息**。

# 事务

## [UnitOfWork]

# as

**作用**：安全转换，失败返回null

**应用范围**：只能用于引用类型或可空值类型，不能直接as int，因为值类型不可能为null，需要的话写成int？。

# JArray

代表JSON里的数组

`JArray` 来自 Newtonsoft.Json（Json.NET），它的类型体系是这样的：`JToken` 是抽象基类，`JContainer` 是能包含其他节点的基类，`JArray` 表示 JSON 数组，`JObject` 表示 JSON 对象，`JValue` 表示字符串、数字、布尔、null 这些原生值。

| 类型      | 对应 JSON | 长相                           |
| --------- | --------- | ------------------------------ |
| `JObject` | 对象      | `{ "code": 0, "data": [] }`    |
| `JArray`  | 数组      | `[ { "id": 1 }, { "id": 2 } ]` |
| `JValue`  | 单个值    | `"abc"`、`123`、`true`、`null` |

# 匿名类型

**作用**：用来在不定义专门类的情况下，临时把一组只读属性打包成一个对象。

```C#
var loginData = new
{
    appKey = _erpSettings.AppKey,
    appSecret = _erpSettings.AppSecret
};
```

