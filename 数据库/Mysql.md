# 概念（基础篇）

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\MySQL流程.png)

## 第一步：连接器

- 与客户端进行三次握手建立连接；（MySQL是基于TCP协议进行传输的）
- 检验客户端的用户名和密码，如果用户名或密码不正确，则会报错；
- 如果用户名和密码都正确，会读取该用户权限，后面的权限逻辑判断都基于此时读取到的权限；

```bash
# 连接命令
# -h 指定 MySQL 服务器的 IP 地址，如果是连接本地的 MySQL 服务，可以不用这个参数
# -u 指定用户名，管理员角色名为 root
# -p 指定密码，如果命令行中不填写密码，就需要在交互对话里输入密码
mysql -h$ip -u$user -p

# 示例
mysql -u root -p
```

```bash
# 查询 MySQL 服务被多少客户端连接
mysql> show processlist;
```

```bash
# 查看空闲时间
mysql> show variables like 'wait_timeout';
```

```bash
# 手动断开空闲进程
mysql> kill connection + id;
```

```bash
# 查询 MySQL 最大连接数
mysql> show variables like 'max_connections';
```

注意：长连接可能会造成内存增多，因为 MySQL 在执行查询过程中临时使用内存管理连接对象，这些连接对象资源只有在连接断开时才会释放。如果长连接累计很多，将导致 MySQL 服务占用内存太大，有可能会被系统强制杀掉，这样会发生 MySQL 服务异常重启的现象。

**解决办法**：

1. 定期断开长连接。
2. 客户端重置连接。MySQL 5.7 版本实现了 `mysql_reset_connection()`函数的接口。该过程不需要重连和重新做权限验证，但是会将连接恢复到刚刚创建完时的状态。

## 第二步：查询缓存

连接器的工作完成后，客户端就可以向 MySQL 语句了，MySQL 服务收到 SQL 语句后，就会解析出 SQL 语句的第一个字段，看看是什么类型的语句。
如果 SQL 是查询语句（select 语句），MySQL 就会先去查询缓存（Query Cache）里查找缓存数据，看看之前有没有执行过这一条命令，这个查询缓存是以 key-value 形式保存在内存中的，key 为 SQL 查询语句，value 为 SQL 语句查询的结果。
如果查询的语句命中查询缓存，那么就会直接返回 value 给客户端。如果查询的语句没有命中查询缓存中，那么就要往下继续执行，等执行完后，查询的结果就会被存入查询缓存中。
注意：一个表有更新操作，那么这个表的查询缓存就会被情况。因此 MySQL 8.0 版本直接将查询缓存删掉了。

## 第三步：解析器

**词法分析**

MySQL 会根据你输入的字符串识别出关键字出来。例如，SQL 语句 `select username from userinfo`,在分析之后会得到 4 个 Token，其中有 2 个 Keyword，分别为 `select` 和 `from`。

| 关键字 | 非关键字 | 关键字 | 非关键字 |
| ------ | -------- | ------ | -------- |
| select | username | from   | userinfo |

**语法分析**

根据词法分析的结果，语法解析器会根据语法规则，判断你输入的这个 SQL 语句是否满足 MySQL 语法，如果没问题就会构建出 SQL 语法树，这样方便后面模块获取 SQL 类型、表名、字段名、where条件等等。

如果我们输入的 SQL 语句语法不对，就会在解析器这个阶段报错。

## 第四步：执行SQL

### 预处理器

### 优化器

### 执行器









# 语法

## TRUNCATE TABLE

含义：删除所有数据，自动把增主键的计数器重置为1。

```mysql
TRUNCATE TABLE 你的表名;
```

**id顺序重排**

```mysql
SET SQL_SAFE_UPDATES = 0;

UPDATE 你的表名 t
JOIN (
    SELECT Id, ROW_NUMBER() OVER (ORDER BY Id) AS NewId
    FROM 你的表名
) x ON t.Id = x.Id
SET t.Id = x.NewId;
```

## 表中某一字段整体变更

```mysql
UPDATE 数据库名.表名 SET RunStatus = 'Enable';
```

# 安装

打开官网后，选择 **MySQL Community Server**，进入下载页面；
https://dev.mysql.com/downloads/mysql/

![mysql下载1](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\mysql下载1.png)

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\mysql下载.png)

查看 mysql 是否安装成功（建议用管理员身份运行）

```mysql
mysql --version
```

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\version.png)

安装 mysql

```mysql
mysqld --install
```

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\install.png)

启动服务

```mysql
net start mysql
```

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\start.png)

登录验证

```mysql
mysql -u root -p
```

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\登录验证.png)

创建一个数据库（数据库名根据项目不同命名）

```mysql
CREATE DATABASE chenghuiecs CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

退出 MySQL

```mysql
EXIT;
```

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\exit.png)



# 配置调整

## **调整 MySQL 配置：增加最大连接数**

检查 MySQL 服务端的连接数限制。

- 打开 MySQL 配置文件（Windows 下为 `my.ini`），在 `[mysqld]` 节点下检查或添加 `max_connections` 参数。默认值通常为 151，对于高并发调度系统可能不够。
- 建议将其调大，例如设置为 500 或 1000，然后重启 MySQL 服务。

注意：若目录下无**my.ini**文件，则在对应目录（如：~\MySQL Server 8.4）新建文件。文件内容如下：

```ini
[mysqld]
# 安装目录
basedir = D:/MySQL/MySQL Server 8.4
# 数据目录（已存在的 data 文件夹）
datadir = D:/MySQL/MySQL Server 8.4/data
# 端口
port = 3306
# 字符集
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci
# 默认存储引擎
default-storage-engine = INNODB
# 最大连接数
max_connections = 200

[client]
port = 3306
default-character-set = utf8mb4
```


## **调整 Windows 注册表：扩大动态端口范围**

Windows 系统默认分配的动态端口数量有限，高并发下容易耗尽。可以通过修改注册表来扩大可用端口范围：

1. 按下 `Win + R`，输入 `regedit` 打开注册表编辑器。
2. 导航到路径：`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`。
3. 在右侧空白处，新建一个 `DWORD (32位) 值`，命名为 `MaxUserPort`，将其值设置为 `65534`（十进制）。
4. 修改完成后，**重启计算机**使配置生效。

## **调整 Windows 注册表：缩短 TIME_WAIT 时间**

当数据库连接关闭后，系统会将其保留在 `TIME_WAIT` 状态一段时间（默认 240 秒），在此期间该端口不能被重用。缩短这个时间可以加快端口回收：

1. 同样在注册表路径 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters` 下。
2. 新建一个 `DWORD (32位) 值`，命名为 `TcpTimedWaitDelay`。
3. 将其值设置为 `30`（十进制，表示 30 秒，最小建议值为 30）。
4. 修改完成后，同样需要**重启计算机**生效。

# 问题

## 1. **mysql 不是内部或外部命令**

   ![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\mysql不是内部命令.png)

​	添加环境变量![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\系统变量.png)

## 2. **MySQL 服务启动失败**

   ![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\start fail.png)

​	初始化数据库

```mysql
mysqld --initialize-insecure
```

​	安装 MySql 目录（如 `cd "C:\Program Files\MySQL\MySQL Server 8.0\bin"`）下会出现一个 data 文件

## 3. **Unable to connect to any of the specified MySQL hosts，10055**

## 4. **MySql服务无法正常启动**

   ![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\服务启动后被停止.png)

   原因是`my.ini`文件配置内容错误。

   将安装目录下 `my.ini` 里的 `default_authentication_plugin=mysql_native_password` 注释掉。

   保存后，在当前 PowerShell 执行下面两行。

   ```powershell
   & 'C:\Program Files\MySQL\MySQL Server 8.4\bin\mysqld.exe' --validate-config --console
   $LASTEXITCODE
   ```

然后重启MySQL服务。

## 5.**密码不正确**

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\密码不正确.png)

**解决方法**：

1. 打开命令行，尝试用 `mysql -u root -p` 登录（如果能登录，没有设置过密码，一般没有密码按回车就行）。

2. 执行 SQL 查询：

   ```bash
   SELECT user, host FROM mysql.user;
   ```

3. 检查是否有 `'root'@'localhost'` 的记录。如果没有，需要创建或修改。

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\账户信息.jpg)

从 MySQL 8.0 开始，默认使用 `caching_sha2_password` 作为认证插件。而旧版 Navicat 或某些客户端可能不支持该插件，导致认证失败。

- 解决方法：

  1. 登录 MySQL 后，执行：

     ```
     ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '你的新密码';
     FLUSH PRIVILEGES;
     ```

  2. 这会强制将 root 用户的认证方式改为更兼容的 `mysql_native_password`。

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\设置密码.jpg)

## 6.输入密码不正确

![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\密码错误.png)

**解决方法**

1. 选中对应数据库，右键 ——》编辑连接。

2. 修改密码为你设置的密码，点击确定。

   ![](D:\Project\Knowledge-Burger\Picture\数据库\Mysql\修改密码.png)