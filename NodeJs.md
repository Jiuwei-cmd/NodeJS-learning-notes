# NodeJS入门

## 为什么要学习NodeJS

1. 可以让其他人访问我们编写的网页

2. 为后续的框架学习打基础

## NodeJS是什么

[NodeJS官方网站](https://nodejs.org/en)：Node.js@ is an open-source, cross-platform JavaScript runtime environment.

`Node.js`是一个开源的、跨平台的`JavaScript`运行环境

通俗来讲：`Node.js`就是一款应用程序，是一款软件，它可以运行`JavaScript`

## NodeJS的作用

1. 开发服务器应用
   ![baaf54e5-a68a-40ef-8441-685fc3b7af46](file:///C:/Users/26256/Pictures/Typedown/baaf54e5-a68a-40ef-8441-685fc3b7af46.png)

2. 开发工具类应用
   ![dfa1ab78-a6b9-40f6-965e-3b449ef04306](file:///C:/Users/26256/Pictures/Typedown/dfa1ab78-a6b9-40f6-965e-3b449ef04306.png)

3. 开发桌面端应用
   ![6e3eb868-3e48-4148-b7bd-9589422260ee](file:///C:/Users/26256/Pictures/Typedown/6e3eb868-3e48-4148-b7bd-9589422260ee.png)

## NodeJS的安装

官方网站下载

![ea1b6434-e188-4808-8c80-2a76b313f409](file:///C:/Users/26256/Pictures/Typedown/ea1b6434-e188-4808-8c80-2a76b313f409.png)

![0f007a38-5d9e-45ea-be1c-92ca39e22952](file:///C:/Users/26256/Pictures/Typedown/0f007a38-5d9e-45ea-be1c-92ca39e22952.png)

看是否安装成功

![320ada31-dd66-4924-90f3-09a7f62d7573](file:///C:/Users/26256/Pictures/Typedown/320ada31-dd66-4924-90f3-09a7f62d7573.png)

## 命令行

命令的结构：

![f423abc0-f4dc-4f8b-abaa-677b721fdc86](file:///C:/Users/26256/Pictures/Typedown/f423abc0-f4dc-4f8b-abaa-677b721fdc86.png)

cmd常用命令

| 说明     | 操作   |
| ------ | ---- |
| 切换盘符   | C：D： |
| 切换工作目录 | cd   |
| 查看目录文件 | dir  |

Node.js初体验

![7e513119-dd79-4e20-8bea-5bdaa1d87811](file:///C:/Users/26256/Pictures/Typedown/7e513119-dd79-4e20-8bea-5bdaa1d87811.png)

## NodeJS注意点

`Node.js`中不能使用`BOM`和`DOM`的`API`

`Node.js`中的顶级对象为`global`,也可以用`globalThis`访问顶级对象。

# Buffer（缓冲器）

## 概念

Buffer 是一个类似于数组的 <mark>对象</mark> ，用于表示固定长度的字节序列

Buffer 本质是一段<mark>内存空间</mark>，专门用来处理 <mark>二进制数据</mark> 。

![2e8de58c-62f9-4374-a67e-59ab19d66fdd](file:///C:/Users/26256/Pictures/Typedown/2e8de58c-62f9-4374-a67e-59ab19d66fdd.png)

## 特点

1. Buffer 大小固定且无法调整

2. Buffer 性能较好，可以直接对计算机内存进行操作

3. 每个元素的大小为 1 字节（byte）

![1cc6ae36-1359-4f22-b98e-bca8a4d86326](file:///C:/Users/26256/Pictures/Typedown/1cc6ae36-1359-4f22-b98e-bca8a4d86326.png)

## 创建

### 1.创建 Buffer

Node.js 中创建 Buffer 的方式主要如下几种：

1. Buffer.alloc
   ![727115ea-c9df-478c-aacf-e8b7a476ba63](file:///C:/Users/26256/Pictures/Typedown/727115ea-c9df-478c-aacf-e8b7a476ba63.png)

2. Buffer.allocUnsafe
   ![92ecb1c0-0d19-43a9-843d-42dd06010824](file:///C:/Users/26256/Pictures/Typedown/92ecb1c0-0d19-43a9-843d-42dd06010824.png)

3. Buffer.from
   ![38d7fef0-28f0-4aec-bce2-24dc0475a4b6](file:///C:/Users/26256/Pictures/Typedown/38d7fef0-28f0-4aec-bce2-24dc0475a4b6.png)

### 2.Buffer 与字符串的转化

我们可以借助 toString 方法将 Buffer 转为字符串

![683dde62-9f55-4ea0-ac04-a3356eeacba7](file:///C:/Users/26256/Pictures/Typedown/683dde62-9f55-4ea0-ac04-a3356eeacba7.png)

![8e08d644-f5f0-4b66-abba-65ecdba0c0da](file:///C:/Users/26256/Pictures/Typedown/8e08d644-f5f0-4b66-abba-65ecdba0c0da.png)

### 3.Buffer 的读写

Buffer 可以直接通过 [] 的方式对数据进行处理。

![82f9c576-51b1-4055-a911-7161c783f0de](file:///C:/Users/26256/Pictures/Typedown/82f9c576-51b1-4055-a911-7161c783f0de.png)

> 注意：
> 
> 1. 如果修改的数值超过 255 ，则超过 8 位数据会被舍弃
> 
> 2. 一个 utf-8 的字符 一般 占 3 个字节

# 计算机基础

## 基本组成

![255d1472-25e3-4b93-a255-8b56b453c10d](file:///C:/Users/26256/Pictures/Typedown/255d1472-25e3-4b93-a255-8b56b453c10d.png)

![7e0a8714-e22d-46df-b70d-28f5bbb3125f](file:///C:/Users/26256/Pictures/Typedown/7e0a8714-e22d-46df-b70d-28f5bbb3125f.png)![b8224c23-4365-4e81-9645-646085cc4f4b](file:///C:/Users/26256/Pictures/Typedown/b8224c23-4365-4e81-9645-646085cc4f4b.png)

当我们把电脑组装好了之后还不能去使用，因为还缺乏操作系统

## 操作系统

是一种应用程序，用来管理和调度硬件资源

![da6dfa54-df20-4170-a3fb-0c03efe824d3](file:///C:/Users/26256/Pictures/Typedown/da6dfa54-df20-4170-a3fb-0c03efe824d3.png)

## 程序运行的基本流程

![eb85d0b7-5efd-401b-8a33-543711e0bf19](file:///C:/Users/26256/Pictures/Typedown/eb85d0b7-5efd-401b-8a33-543711e0bf19.png)

程序**一般**保存在硬盘中，软件安装的过程就是将程序写入硬盘的过程。

程序在运行时会加载进入内存，然后由CPU读取并执行程序。

## 进程与线程

进程是程序的一次执行过程

![e943468e-6750-4fe8-a7cc-0722e969705c](file:///C:/Users/26256/Pictures/Typedown/e943468e-6750-4fe8-a7cc-0722e969705c.png)

线程是一个进程中执行的一个执行流，一个线程是属于某个进程的

一个进程至少包含一个线程

# fs模块

`fs` 全称为 `file system` ，称之为 <mark>文件系统</mark> ，是 `Node.js` 中的 <mark>内置模块</mark> ，可以对计算机中的磁盘进行操作。

## 文件写入

文件写入就是将 <mark>数据</mark> 保存到 <mark>文件</mark> 中，我们可以使用如下几个方法来实现该效果

![74d3d55f-a335-4363-82ab-6b76c9e32d42](file:///C:/Users/26256/Pictures/Typedown/74d3d55f-a335-4363-82ab-6b76c9e32d42.png)

### writeFile 异步写入

语法： `fs.writeFile(file, data[, options], callback)`

参数说明：

- `file` 文件名

- `data` 待写入的数据

- `options` 选项设置 （可选）

- `callback` 写入回调

返回值： `undefined`

代码示例：

![d21ef7de-91b3-45c3-be0e-d2a8707e5e51](file:///C:/Users/26256/Pictures/Typedown/d21ef7de-91b3-45c3-be0e-d2a8707e5e51.png)

### writeFileSync 同步写入

语法: `fs.writeFileSync(file, data[, options])`

参数与 `fs.writeFile` 大体一致，只是没有 `callback` 参数

返回值： `undefined`

代码示例：

![4b5746e2-b0b9-45d9-8416-39233cb92fce](file:///C:/Users/26256/Pictures/Typedown/4b5746e2-b0b9-45d9-8416-39233cb92fce.png)

> Node.js 中的磁盘操作是由其他 <mark>线程</mark> 完成的，结果的处理有两种模式：
> 
> - 同步处理 JavaScript 主线程 <mark>会等待</mark> 其他线程的执行结果，然后再继续执行主线程的代码，<mark>效率较低</mark>
> 
> - 异步处理 JavaScript 主线程 <mark>不会等待</mark> 其他线程的执行结果，直接执行后续的主线程代码，<mark>效率较好</mark>

### appendFile / appendFileSync 追加写入

appendFile 作用是在文件尾部追加内容，appendFile 语法与 writeFile 语法完全相同

语法:

`fs.appendFile(file, data[, options], callback)`

`fs.appendFileSync(file, data[, options])`

返回值： 二者都为 `undefined`

实例代码：

![9dc6971f-a87b-4828-b397-a312cef907e3](file:///C:/Users/26256/Pictures/Typedown/9dc6971f-a87b-4828-b397-a312cef907e3.png)

### createWriteStream 流式写入

语法： `fs.createWriteStream(path[, options])`

参数说明：

- `path` 文件路径

- `options` 选项配置（ <mark>可选</mark> ）

返回值： `Object`

代码示例：

![0cb8cc9d-ccdd-4d48-bb9f-d5f3ea6de1a7](file:///C:/Users/26256/Pictures/Typedown/0cb8cc9d-ccdd-4d48-bb9f-d5f3ea6de1a7.png)

> <mark>程序打开一个文件是需要消耗资源的</mark> ，流式写入可以减少打开关闭文件的次数。
> 
> 流式写入方式适用于 <mark>大文件写入或者频繁写入</mark> 的场景, `writeFile` 适合于 <mark>写入频率较低的场景</mark>

### 写入文件的场景

<mark>文件写入</mark> 在计算机中是一个非常常见的操作，下面的场景都用到了文件写入

- 下载文件

- 安装软件

- 保存程序日志，如 Git

- 编辑器保存文件

- 视频录制

> 当<mark> 需要持久化保存数据</mark> 的时候，应该想到 <mark>文件写入</mark>

## 文件读取

文件读取顾名思义，就是通过程序从文件中取出其中的数据，我们可以使用如下几种方式：

![add4e3cb-db68-4dd4-b833-12018090b6bd](file:///C:/Users/26256/Pictures/Typedown/add4e3cb-db68-4dd4-b833-12018090b6bd.png)

### readFile 异步读取

语法： `fs.readFile(path[, options], callback)`

参数说明：

- `path` 文件路径

- `options` 选项配置

- `callback` 回调函数

返回值： `undefined`

代码示例：

![a42c64d5-d0ee-4f5e-b12f-10f6602afd28](file:///C:/Users/26256/Pictures/Typedown/a42c64d5-d0ee-4f5e-b12f-10f6602afd28.png)

### readFileSync 同步读取

语法： `fs.readFileSync(path[, options])`

参数说明：

`path` 文件路径

`options` 选项配置

返回值： `string | Buffer`

代码示例：

![135a48cd-23c5-439d-9e8d-b5c36d4b4963](file:///C:/Users/26256/Pictures/Typedown/135a48cd-23c5-439d-9e8d-b5c36d4b4963.png)

### createReadStream 流式读取

语法： `fs.createReadStream(path[, options])`

参数说明：

- `path` 文件路径

- `options` 选项配置（ 可选 ）

返回值： `Object`

代码示例：

![9a726a51-beff-47b8-b639-0eecbbd3b089](file:///C:/Users/26256/Pictures/Typedown/9a726a51-beff-47b8-b639-0eecbbd3b089.png)

### 文件复制

![6403e117-4988-45df-90a0-38086c18f80b](file:///C:/Users/26256/Pictures/Typedown/6403e117-4988-45df-90a0-38086c18f80b.png)

### 读取文件应用场景

- 电脑开机

- 程序运行

- 编辑器打开文件

- 查看图片

- 播放视频

- 播放音乐

- Git 查看日志

- 上传文件

- 查看聊天记录

## 文件移动与重命名

在 `Node.js` 中，我们可以使用 `rename` 或 `renameSync `来移动或重命名 <mark>文件或文件夹</mark>

语法：

`fs.rename(oldPath, newPath, callback)`

`fs.renameSync(oldPath, newPath)`

参数说明：

- `oldPath` 文件当前的路径

- `newPath` 文件新的路径

- `callback` 操作后的回调

代码示例：

![b1b84675-ce6d-4ac1-9c34-0172fa24e749](file:///C:/Users/26256/Pictures/Typedown/b1b84675-ce6d-4ac1-9c34-0172fa24e749.png)

## 文件删除

在 `Node.js` 中，我们可以使用 `unlink` 或 `unlinkSync` 来删除文件

语法：

`fs.unlink(path, callback)`

`fs.unlinkSync(path)`

参数说明：

- path 文件路径

- callback 操作后的回调

代码示例：

![16e69d90-83b2-4a3a-9e91-e0476523eeb6](file:///C:/Users/26256/Pictures/Typedown/16e69d90-83b2-4a3a-9e91-e0476523eeb6.png)

## 文件夹操作

借助` Node.js` 的能力，我们可以对文件夹进行 <mark>创建</mark> 、 <mark>读取</mark> 、 <mark>删除</mark> 等操作

### mkdir 创建文件夹

在 `Node.js` 中，我们可以使用 `mkdir` 或 `mkdirSync `来创建文件夹

语法：

`fs.mkdir(path[, options], callback)`

`fs.mkdirSync(path[, options])`

参数说明：

- `path` 文件夹路径

- `options` 选项配置（ 可选 ）

- `callback` 操作后的回调

示例代码：

![f779945c-507e-4834-8f85-fcfb9e436d74](file:///C:/Users/26256/Pictures/Typedown/f779945c-507e-4834-8f85-fcfb9e436d74.png)

### readdir 读取文件夹

在 `Node.js` 中，我们可以使用 `readdir` 或 `readdirSync` 来读取文件夹

语法：

`fs.readdir(path[, options], callback)`

`fs.readdirSync(path[, options])`

参数说明：

- `path` 文件夹路径

- `options` 选项配置（ 可选 ）

- `callback` 操作后的回调

示例代码：

![4360486b-f100-4d3e-8522-1eaa166c4989](file:///C:/Users/26256/Pictures/Typedown/4360486b-f100-4d3e-8522-1eaa166c4989.png)

### rmdir 删除文件夹

在 `Node.js` 中，我们可以使用 `rmdir `或 `rmdirSync `来删除文件夹

语法：

`fs.rmdir(path[, options], callback)`

`fs.rmdirSync(path[, options])`

参数说明：

- `path `文件夹路径

- `options `选项配置（ 可选 ）

- `callback `操作后的回调

示例代码：

![782baf12-3c4a-40f1-8f9a-cfba5baf77f8](file:///C:/Users/26256/Pictures/Typedown/782baf12-3c4a-40f1-8f9a-cfba5baf77f8.png)

## 查看资源状态

在 `Node.js` 中，我们可以使用 `stat` 或 `statSync `来查看资源的详细信息

语法：

`fs.stat(path[, options], callback)`

`fs.statSync(path[, options])`

参数说明：

- `path` 文件夹路径

- `options` 选项配置（ 可选 ）

- `callback` 操作后的回调

示例代码：

![5e6805e8-2f85-4c19-9f90-d59d82268586](file:///C:/Users/26256/Pictures/Typedown/5e6805e8-2f85-4c19-9f90-d59d82268586.png)

## 相对路径问题

`fs` 模块对资源进行操作时，路径的写法有两种：

相对路径

- `./座右铭.txt` 当前目录下的座右铭.txt

- `座右铭.txt `等效于上面的写法

- `../座右铭.txt `当前目录的上一级目录中的座右铭.txt

绝对路径

- `D:/Program Files windows` 系统下的绝对路径

- `/usr/bin` Linux 系统下的绝对路径

> 相对路径中所谓的 <mark>当前目录</mark> ，指的是 <mark>命令行的工作目录</mark> ，而并非是文件的所在目录
> 
> 所以当命令行的工作目录与文件所在目录不一致时，会出现一些 BUG

![1d44b19a-986c-409f-b865-271e5a3d4474](file:///C:/Users/26256/Pictures/Typedown/1d44b19a-986c-409f-b865-271e5a3d4474.png)

## __dirname

`__dirname` 与 `require `类似，都是 `Node.js` 环境中的'全局'变量

`__dirname` 保存着 当前文件所在目录的绝对路径 ，可以使用 `__dirname` 与文件名拼接成绝对路径

代码示例：

![8312dd2b-4c34-4e5c-93b2-b670755cc815](file:///C:/Users/26256/Pictures/Typedown/8312dd2b-4c34-4e5c-93b2-b670755cc815.png)

> 使用 `fs `模块的时候，尽量使用 `__dirname` 将路径转化为绝对路径，这样可以避免相对路径产生的`Bug`

## 批量重命名

```javascript
// 导入 fs 模块
const fs = require('fs')

// 读取 code 文件夹
const files = fs.readdirSync('./代码01')

// 遍历数组
files.forEach(item => {
    // 拆分文件名
    let data = item.split('-')
    let [num, name] = data
    if(Number(num) < 10){
        num = '0' + num;
    }
    let newName = num + '-' + name
    // 重命名
    fs.renameSync(`./代码01/${item}`, `./代码01/${newName}`)
})
```

# HTTP 协议

## 概念

`HTTP（hypertext transport protocol）`协议；中文叫超文本传输协议,是一种基于`TCP/IP`的应用层通信协议

这个协议详细规定了 <mark>浏览器</mark> 和万维网 <mark>服务器</mark> 之间互相通信的规则。

协议中主要规定了两个方面的内容

- 客户端：用来向服务器发送数据，可以被称之为请求报文

- 服务端：向客户端返回数据，可以被称之为响应报文

> 报文：可以简单理解为就是一堆字符串

## 请求报文的组成

- 请求行

- 请求头

- 空行

- 请求体

![e448cfd7-d664-42be-acaf-11e29ce50cd0](file:///C:/Users/26256/Pictures/Typedown/e448cfd7-d664-42be-acaf-11e29ce50cd0.png)

### HTTP 的请求行

![d7830827-ef54-4dd8-bf1c-f32a207596aa](file:///C:/Users/26256/Pictures/Typedown/d7830827-ef54-4dd8-bf1c-f32a207596aa.png)

请求方法（`get、post、put、delete`等）

![4392524d-85ef-4324-b56b-3524879a2129](file:///C:/Users/26256/Pictures/Typedown/4392524d-85ef-4324-b56b-3524879a2129.png)

请求 URL（统一资源定位器）

![a3f714ab-7259-4d61-9764-17920d6d1e38](file:///C:/Users/26256/Pictures/Typedown/a3f714ab-7259-4d61-9764-17920d6d1e38.png)

例如：`http://www.baidu.com:80/index.html?a=100&b=200#logo`

- `http`： 协议（`https、ftp、ssh`等）

- www.baidu.com 域名

- `80` 端口号

- `/index.html` 路径

- `a=100&b=200` 查询字符串

- `logo `哈希（锚点链接）

`HTTP`协议版本号

![1af6a581-8e30-49ea-8587-4de3e9766e2d](file:///C:/Users/26256/Pictures/Typedown/1af6a581-8e30-49ea-8587-4de3e9766e2d.png)

### HTTP 请求头

格式：『头名：头值』

常见的请求头有：

![b0d2704e-2bad-43ef-9a3f-5d6c56239e60](file:///C:/Users/26256/Pictures/Typedown/b0d2704e-2bad-43ef-9a3f-5d6c56239e60.png)

### HTTP 的请求体

请求体内容的格式是非常灵活的，

（可以是空）==> GET请求，

（也可以是字符串，还可以是JSON）===> POST请求

例如：

- 字符串：keywords=手机&price=2000

- JSON：{"keywords":"手机","price":2000}

![8b531247-e7e2-4f8d-8d40-f805003ae648](file:///C:/Users/26256/Pictures/Typedown/8b531247-e7e2-4f8d-8d40-f805003ae648.png)

## 响应报文的组成

![e14c078d-e1d5-4b65-abf7-fb1dc6429e63](file:///C:/Users/26256/Pictures/Typedown/e14c078d-e1d5-4b65-abf7-fb1dc6429e63.png)

### 响应行

![420bc8ff-2eb0-4c00-bda2-8bf410b9ac2c](file:///C:/Users/26256/Pictures/Typedown/420bc8ff-2eb0-4c00-bda2-8bf410b9ac2c.png)

- HTTP/1.1：HTTP协议版本号

- 响应状态码 ：200 请求成功、404 Not Found 找不到资源 、500 Internal Server Error 服务器内部错误
  还有一些状态码，参考：[HTTP 响应状态码 - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status) 
  ![122f5685-9f8e-4a49-85be-adedae5da0b7](file:///C:/Users/26256/Pictures/Typedown/122f5685-9f8e-4a49-85be-adedae5da0b7.png)

- OK：响应状态描述
  ![e5899064-2501-4d78-8e9b-ad3732f86cb2](file:///C:/Users/26256/Pictures/Typedown/e5899064-2501-4d78-8e9b-ad3732f86cb2.png)

> 响应状态码和响应字符串关系是<mark>一一对应</mark>的。

## 响应头

HTTP/1.1 200 OK空行

![86d1aa41-93ad-46dd-9989-36e06ee9e546](file:///C:/Users/26256/Pictures/Typedown/86d1aa41-93ad-46dd-9989-36e06ee9e546.png)

## 响应体

响应体内容的类型是非常灵活的，常见的类型有 HTML、CSS、JS、图片、JSON

# 网络基础概念

## IP的介绍

IP称为IP地址，本身也是一个数字标识，例如 192.168.1.3，其实一共是32bit，每八位进行转换成10进制

作用：IP用来表示网络中的设备，实现设备间通信

## IP的分类

![a281ea7a-b8c9-4bfc-9aba-271c487d87d3](file:///C:/Users/26256/Pictures/Typedown/a281ea7a-b8c9-4bfc-9aba-271c487d87d3.png)

![472fb8b9-62b8-4be8-a6c7-1ac74aaa1672](file:///C:/Users/26256/Pictures/Typedown/472fb8b9-62b8-4be8-a6c7-1ac74aaa1672.png)

## 端口

端口就是应用程序的数字标识，一台现代计算机有65536个端口（0~65535）

一个应用程序可以使用一个或多个端口

作用：实现不同主机应用程序之间的通信

![216fc50a-fab3-47f8-ab17-a8647f74ba4f](file:///C:/Users/26256/Pictures/Typedown/216fc50a-fab3-47f8-ab17-a8647f74ba4f.png)

# 创建 HTTP 服务

使用 `nodejs` 创建 `HTTP` 服务

操作步骤

```javascript
//1. 导入 http 模块
const http = require('http');

//2. 创建服务对象 create 创建 server 服务
// request 意为请求. 是对请求报文的封装对象, 通过 request 对象可以获得请求报文的数据
// response 意为响应. 是对响应报文的封装对象, 通过 response 对象可以设置响应报文
const server = http.createServer((request, response) => {
    response.end('Hello HTTP server');
});

//3. 监听端口, 启动服务
server.listen(9000, () => {
    console.log('服务已经启动, 端口 9000 监听中...');
});
```

> `http.createServer` 里的回调函数的执行时机： <mark>当接收到 `HTTP` 请求的时候，就会执行</mark> 

注意事项：

1. 命令行 `ctrl + c` 停止服务

2. 当服务启动后，更新代码 <mark>必须重启服务才能生效</mark>

3. 响应内容中文乱码的解决办法
   
   ```javascript
   response.setHeader('content-type','text/html;charset=utf-8');
   ```

4. 端口号被占用
   
   ```javascript
   Error: listen EADDRINUSE: address already in use :::9000
   ```
   
   1）关闭当前正在运行监听端口的服务 （ 使用较多 ）
   2）修改其他端口号

5. `HTTP `协议默认端口是 80 。`HTTPS `协议的默认端口是 443, `HTTP `服务开发常用端口有 3000，8080，8090，9000 等

> 如果端口被其他程序占用，可以使用 <mark>资源监视器</mark> 找到占用端口的程序，然后使用 <mark>任务管理器</mark> 关闭对应的程序

## 浏览器查看 HTTP 报文

## 获取 HTTP 请求报文

想要获取请求的数据，需要通过 request 对象

![023ad711-6027-408d-9f1e-733582e18722](file:///C:/Users/26256/Pictures/Typedown/023ad711-6027-408d-9f1e-733582e18722.png)

注意事项：

1. `request.url` 只能获取<mark>路径以及查询字符串</mark>，无法获取 `URL` 中的域名以及协议的内容

2. `request.headers` 将请求信息转化成一个对象，并将属性名都转化成了『小写』

3. 关于路径：如果访问网站的时候，只填写了 IP 地址或者是域名信息，此时请求的路径为『 / 』

4. 关于 `favicon.ico`：这个请求是属于浏览器自动发送的请求

![d38ab0b6-029a-4294-af95-5091ac425292](file:///C:/Users/26256/Pictures/Typedown/d38ab0b6-029a-4294-af95-5091ac425292.png)

获取请求体：

![b71a5a8d-0672-46b6-bc07-4f0037f39cc8](file:///C:/Users/26256/Pictures/Typedown/b71a5a8d-0672-46b6-bc07-4f0037f39cc8.png)

获取请求路径与查询字符串：

![5615efc5-df1b-4598-a335-a81d71d6f698](file:///C:/Users/26256/Pictures/Typedown/5615efc5-df1b-4598-a335-a81d71d6f698.png)

获取请求路径与查询字符串的另外一种方式：

![08c40419-1373-418a-a8fd-f2c4b32f4664](file:///C:/Users/26256/Pictures/Typedown/08c40419-1373-418a-a8fd-f2c4b32f4664.png)

## 练习

按照以下要求搭建 HTTP 服务

![c4c9e190-3991-48d4-8cef-b7696393c0b6](file:///C:/Users/26256/Pictures/Typedown/c4c9e190-3991-48d4-8cef-b7696393c0b6.png)

```javascript
// 1. 导入 http 模块
const http = require('http')

// 2. 创建服务对象
const server = http.createServer((request, response) => {
    // 获取请求的方法
    let {method} = request
    // 获取请求的 url 路径
    let {pathname} = new URL(request.url, 'http://127.0.0.1')
    console.log(method)
    console.log(pathname)
    response.setHeader('content-type', 'text/html;charset=utf-8')
    if(method === 'GET' && pathname === '/login'){
        response.end('登录页面')
    }else if(method === 'GET' && pathname === '/reg'){
        response.end('注册页面')
    }else{
        response.end('404 Not Found')
    }
})

// 3. 监听端口 启动服务
server.listen(9000, () => {
    console.log('服务已经启动.. 端口 9000 监听中....')
})
```

## 设置 HTTP 响应报文

![bc854b4f-2316-44dd-82f3-e816b605be8f](file:///C:/Users/26256/Pictures/Typedown/bc854b4f-2316-44dd-82f3-e816b605be8f.png)

![37de3abd-15a6-4bc1-9c6b-5666dd03dc5f](file:///C:/Users/26256/Pictures/Typedown/37de3abd-15a6-4bc1-9c6b-5666dd03dc5f.png)

练习：搭建 `HTTP `服务，响应一个 4 行 3 列的表格，并且要求表格有 <mark>隔行换色效果</mark> ，且 点击 单元格能 <mark>高亮显示</mark>

```javascript
// 导入 http 模块
const http = require('http')

// 创建服务对象
const server = http.createServer((request, response) => {
    response.end(`
        <!DOCTYPE html>
        <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>Document</title>
            <style>
            td{
                padding: 20px 40px
            }
            table tr:nth-child(odd){
                background: #aef
            }
            table tr:nth-child(even){
            background: #fcd
            }
            table, td{
                border-collapse: collapse
            }
            </style>
        </head>
        <body>
            <table border="1">
            <tr><td></td><td></td><td></td></tr>
            <tr><td></td><td></td><td></td></tr>
            <tr><td></td><td></td><td></td></tr>
            <tr><td></td><td></td><td></td></tr>
            </table>
            <script>
            // 获取所有的 td
            let tds = document.querySelectorAll('td')
            // 遍历
            tds.forEach(item => {
                item.onclick = function(){
                    this.style.background = '#222'
                }    
            })
            </script>
        </body>
        </html>
        `)
})

// 监听端口， 启动服务
server.listen(9000, () => {
    console.log('服务已经启动')
})
```

优化：

![24ff43d3-bff3-4bef-83e1-bc544ee00856](file:///C:/Users/26256/Pictures/Typedown/24ff43d3-bff3-4bef-83e1-bc544ee00856.png)

## 网页资源的基本加载过程

![4bcdbaae-fc3d-4b4e-adab-626a6e944557](file:///C:/Users/26256/Pictures/Typedown/4bcdbaae-fc3d-4b4e-adab-626a6e944557.png)

网页资源的加载都是循序渐进的，首先获取 `HTML `的内容， 然后解析 `HTML `在发送其他资源的请求，如`CSS`，`Javascript`，图片等。 理解了这个内容对于后续的学习与成长有非常大的帮助

### 实现网页引入外部资源

```javascript
// 导入 http 模块
const http = require('http')
const fs = require('fs')

// 创建服务对象
const server = http.createServer((request, response) => {
    // 获取请求的url的路径
    let {pathname} = new URL(request.url, 'http://127.0.0.1')
    if(pathname === '/'){
        // 读取文件内容
        let html = fs.readFileSync(__dirname + '/10_table.html')
        response.end(html)
    }else if(pathname === '/index.css'){
        // 读取文件内容
        let css = fs.readFileSync(__dirname + '/index.css')
        response.end(css)
    }else if(pathname === '/index.js'){
        // 读取文件内容
        let js = fs.readFileSync(__dirname + '/index.js')
        response.end(js)
    }else{
        response.statusCode = 404
        response.end('<h1>404 Not Found</h1>')
    }
})

// 监听端口， 启动服务
server.listen(9000, () => {
    console.log('服务已经启动')
})
```

## 静态资源服务

静态资源是指 <mark>内容长时间不发生改变的资源</mark> ，例如图片，视频，CSS 文件，JS文件，HTML文件，字体文件等

动态资源是指 <mark>内容经常更新的资源</mark> ，例如百度首页，网易首页，京东搜索列表页面等

上面实现网页引入外部资源太过复杂，采用以下简化方法

```javascript
/**
 * 创建一个 HTTP 服务，端口为 9000，满足如下需求
 * GET  /index.html        响应  page/index.html 的文件内容
 * GET  /css/app.css       响应  page/css/app.css 的文件内容
 * GET  /images/logo.png   响应  page/images/logo.png 的文件内容
 */
// 导入 http 模块
const http = require('http')
const fs = require('fs')

// 创建服务对象
const server = http.createServer((request, response) => {
    // 获取请求 url 的路径
    let { pathname } = new URL(request.url, 'http://127.0.0.1')
    // 拼接文件路径
    let filePath = __dirname + '/page' + pathname
    // 读取文件 fs 异步 API
    fs.readFile(filePath, (err, data) => {
      if(err){
        response.statusCode = 500
        response.end('文件读取失败~~')
        return
      }
      // 响应文件内容
      response.end(data)
    })
})

// 监听端口， 启动服务
server.listen(9000, () => {
    console.log('服务已经启动')
})
```

### 网站根目录或静态资源目录

`HTTP` 服务在哪个文件夹中寻找静态资源，那个文件夹就是 <mark>静态资源目录</mark> ，也称之为 <mark>网站根目录</mark>

### 网页中的URL

网页中的 URL 主要分为两大类：相对路径与绝对路径

#### 绝对路径

绝对路径可靠性强，而且相对容易理解，在项目中运用较多

![136cbd1f-8385-4e4a-a544-9d3667a36800](file:///C:/Users/26256/Pictures/Typedown/136cbd1f-8385-4e4a-a544-9d3667a36800.png)

#### 相对路径

相对路径在发送请求时，需要与当前页面 `URL` 路径进行 <mark>计算</mark> ，得到完整 `URL` 后，再发送请求，学习阶段用的较多

![ea311974-c50f-46e1-b899-2bde695b8d83](file:///C:/Users/26256/Pictures/Typedown/ea311974-c50f-46e1-b899-2bde695b8d83.png)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <!-- 绝对路径 -->
     <a href="https://www.baidu.com">百度</a>
     <a href="//jd.com">京东</a>
     <a href="/search">搜索</a>
     <hr>
     <!-- 相对路径 -->
      <a href="./css/app.css">访问CSS</a>
      <a href="js/app.js">访问JS</a>
      <a href="../img/logo.png">访问图片</a>
      <a href=".../img.logo.png">访问图片</a>
</body>
</html>
```

#### 网页中使用 URL 的场景小结

包括但不限于如下场景：

- a 标签 href

- link 标签 href

- script 标签 src

- img 标签 srcvideo audio 标签 src

- form 中的 action

- AJAX 请求中的 URL

#### 设置资源类型（mime类型）

媒体类型（通常称为 Multipurpose Internet Mail Extensions 或 MIME 类型 ）是一种标准，用来表示<mark>文档、文件或字节流的性质和格式</mark>

```javascript
mime 类型结构： [type]/[subType]
例如： text/html text/css image/jpeg image/png application/json
```

HTTP 服务可以设置响应头 Content-Type 来表明响应体的 MIME 类型，浏览器会根据该类型决定如何处理资源。

下面是常见文件对应的 mime 类型

```javascript
html: 'text/html',
css: 'text/css',
js: 'text/javascript',
png: 'image/png',
jpg: 'image/jpeg',
gif: 'image/gif',
mp4: 'video/mp4',
mp3: 'audio/mpeg',
json: 'application/json'
```

> 对于未知的资源类型，可以选择 <mark>application/octet-stream</mark> 类型，浏览器在遇到该类型的响应时，会对响应体内容进行独立存储，也就是我们常见的 <mark>下载</mark> 效果

应用：

```javascript
/**
 * 创建一个 HTTP 服务，端口为 9000，满足如下需求
 * GET  /index.html        响应  page/index.html 的文件内容
 * GET  /css/app.css       响应  page/css/app.css 的文件内容
 * GET  /images/logo.png   响应  page/images/logo.png 的文件内容
 */
//导入 http 模块
const http = require('http');
const fs = require('fs');
const path = require('path');
//声明一个变量
let mimes = {
  html: 'text/html',
  css: 'text/css',
  js: 'text/javascript',
  png: 'image/png',
  jpg: 'image/jpeg',
  gif: 'image/gif',
  mp4: 'video/mp4',
  mp3: 'audio/mpeg',
  json: 'application/json'
}

//创建服务对象
const server = http.createServer((request, response) => {
  if(request.method !== 'GET'){
    response.statusCode = 405;
    response.end('<h1>405 Method Not Allowed</h1>');
    return;
  }
  //获取请求url的路径
  let {pathname} = new URL(request.url, 'http://127.0.0.1');
  //声明一个变量
  let root = __dirname + '/page';
  // let root = __dirname + '/../';
  //拼接文件路径
  let filePath = root + pathname;
  //读取文件 fs 异步 API
  fs.readFile(filePath, (err, data) => {
    if(err){
      console.log(err);
      //设置字符集
      response.setHeader('content-type','text/html;charset=utf-8');
      //判断错误的代号
      switch(err.code){
        case 'ENOENT':
          response.statusCode = 404;
          response.end('<h1>404 Not Found</h1>');
        case 'EPERM':
          response.statusCode = 403;
          response.end('<h1>403 Forbidden</h1>');
        default:
          response.statusCode = 500;
          response.end('<h1>Internal Server Error</h1>');
      }

      return;
    }
    //获取文件的后缀名
    let ext = path.extname(filePath).slice(1);
    //获取对应的类型
    let type = mimes[ext];
    if(type){
      //匹配到了                          text/html;charset=utf-8
      if(ext === 'html'){
        response.setHeader('content-type', type + ';charset=utf-8');
      }else{
        response.setHeader('content-type', type);
      }
    }else{
      //没有匹配到
      response.setHeader('content-type', 'application/octet-stream');
    }
    //响应文件内容
    response.end(data);
  })

});

//监听端口, 启动服务
server.listen(9000, () => {
  console.log('服务已经启动....')
});
```

#### GET 和 POST

GET 请求的情况：

- 在地址栏直接输入 url 访问

- 点击 a 链接

- `link` 标签引入 `css`

- `script` 标签引入 `js`

- `img` 标签引入图片

- `form` 标签中的 `method` 为 `get` （不区分大小写）

- `ajax` 中的 `get` 请求

POST 请求的情况：

- `form `标签中的 `method `为 `post`（不区分大小写）

- `AJAX `的 `post `请求

区别：

GET 和 POST 是 HTTP 协议请求的两种方式。

- GET 主要用来获取数据，POST 主要用来提交数据

- GET 带参数请求是将参数缀到 URL 之后，在地址栏中输入 url 访问网站就是 GET 请求，POST 带参数请求是将参数放到请求体中

- POST 请求相对 GET 安全一些，因为在浏览器中参数会暴露在地址栏

- GET 请求大小有限制，一般为 2K，而 POST 请求则没有大小限制

# Node.js模块化

问题：

![e532b18a-007a-48dc-8435-bc2c0af99d2f](file:///C:/Users/26256/Pictures/Typedown/e532b18a-007a-48dc-8435-bc2c0af99d2f.png)

我们可以借助模块化工具进行解决

## 介绍

### 什么是模块化与模块 ?

一个复杂的程序文件依据一定规则（规范）拆分成多个文件的过程称之为 <mark>模块化</mark>

其中拆分出的 <mark>每个文件就是一个模块</mark> ，模块的内部数据是私有的，不过模块可以暴露内部数据以便其他模块使用

### 什么是模块化项目 ?

编码时是按照模块一个一个编码的， 整个项目就是一个模块化的项目

### 模块化好处

1. 防止命名冲突

2. 高复用性

3. 高维护性

## 模块暴露数据

### 模块初体验

![8e98c819-b8a2-438b-99f6-eafb9b0184d7](file:///C:/Users/26256/Pictures/Typedown/8e98c819-b8a2-438b-99f6-eafb9b0184d7.png)

### 暴露数据

两种方法：

1. module.exports = value

2. exports.name = value

![e3a90096-98fb-44aa-9e20-e946f4bbd354](file:///C:/Users/26256/Pictures/Typedown/e3a90096-98fb-44aa-9e20-e946f4bbd354.png)

使用时有几点注意：

- `module.exports` 可以暴露 <mark>任意</mark> 数据

- 不能使用 `exports = value` 的形式暴露数据，模块内部 `module` 与 `exports` 的隐式关系`exports = module.exports = {}` ，`require` 返回的是目标模块中 `module.exports` 的值

## 导入（引入）模块

`require` 使用的一些注意事项：

1. 对于自己创建的模块，导入时路径建议写 相对路径 ，且不能省略 `./` 和 `../`

2. `js` 和 `json` 文件导入时可以不用写后缀，`c/c++`编写的 `node` 扩展文件也可以不写后缀，但是一般用不到
   ![b420b39c-2a98-4693-9c01-4a299c98c551](file:///C:/Users/26256/Pictures/Typedown/b420b39c-2a98-4693-9c01-4a299c98c551.png)

3. 如果导入其他类型的文件，会以` js` 文件进行处理

4. 如果导入的路径是个文件夹，则会 首先 检测该文件夹下 `package.json` 文件中 `main` 属性对应的文件，如果存在则导入，反之如果文件不存在会报错。
   ![a607e169-f6bd-4fab-b550-057ae6586784](file:///C:/Users/26256/Pictures/Typedown/a607e169-f6bd-4fab-b550-057ae6586784.png)![1c793ccf-fbee-452f-b3d2-2d986f4b9c8d](file:///C:/Users/26256/Pictures/Typedown/1c793ccf-fbee-452f-b3d2-2d986f4b9c8d.png)![12f0cd46-57c2-4bcb-8d64-f15cdf8e2d93](file:///C:/Users/26256/Pictures/Typedown/12f0cd46-57c2-4bcb-8d64-f15cdf8e2d93.png)
   如果 `main` 属性不存在，或者 `package.json` 不存在，则会尝试导入文件夹下的 `index.js` 和`index.json` ，如果还是没找到，就会报错

5. 导入 `node.js` 内置模块时，直接 `require` 模块的名字即可，无需加 ./ 和 ../

## 导入模块的基本流程

这里我们介绍一下<mark> `require`</mark> 导入 <mark>自定义模块</mark> 的基本流程

1. 将相对路径转为绝对路径，定位目标文件

2. 缓存检测

3. 读取目标文件代码

4. 包裹为一个函数并执行（自执行函数）。通过<mark> `arguments.callee.toString() `</mark>查看自执行函数

5. 缓存模块的值

6. 返回<mark> `module.exports` </mark>的值

```javascript
/**
 * 伪代码
 */

function require(file){
    // 1. 将相对路径转为绝对路径，定位目标文件
    let absolutePath = path.resolve(__dirname, file)

    // 2.缓存检测
    if(caches[absolutePath]){
        return caches[absolutePath]
    }

    // 3. 读取文件的代码
    let code = fs.readFileSync(absolutePath).toString()

    // 4. 包裹一个函数 然后执行
    let module = {}
    let exports = module.exports = {}
    (function (exports, require, module, __filename, __dirname) {
        const test = {
            name: '尚硅谷'
        }
        module.exports = test;
        // 输出
        console.log(arguments.callee.toString())
    })(exports, require, module, __filename, __dirname)

    // 5. 缓存结果
    caches[absolutePath] = module.exports

    // 6. 返回 module.exports 的值
    return module.exports

}

const m = require('./me.js')
```

## CommonJS 规范

<mark>`module.exports` 、 `exports` 以及 `require` </mark>这些都是<mark> `CommonJS`</mark> 模块化规范中的内容。

而 `Node.js` 是实现了 `CommonJS` 模块化规范，二者关系有点像 `JavaScript` 与 `ECMAScript`

# 包管理工具

## 概念介绍

### 包是什么

『包』英文单词是 `package` ，代表了一组特定功能的源码集合

### 包管理工具

管理『包』的应用软件，可以对「包」进行 <mark>下载安装</mark> ， <mark>更新 </mark>， <mark>删除 </mark>， <mark>上传 </mark>等操作

借助包管理工具，可以快速开发项目，提升开发效率

包管理工具是一个通用的概念，很多编程语言都有包管理工具，所以 <mark>掌握好包管理工具非常重要</mark>

### 常用的包管理工具

- <mark>npm</mark>

- yarn

- cnpm

## npm

npm 全称 <mark>`Node Package Manager` </mark>，翻译为中文意思是『Node 的包管理工具』

npm 是 node.js 官方内置的包管理工具，是 <mark>必须要掌握住的工具</mark>

### npm 的安装

`node.js` 在安装时会 <mark>自动安装 `npm` </mark>，所以如果你已经安装了 `node.js`，可以直接使用 `npm`

可以通过<mark> `npm -v` </mark>查看版本号测试，如果显示版本号说明安装成功，反之安装失败

![e0327991-0c54-49bd-a8df-5e19e9d8a9de](file:///C:/Users/26256/Pictures/Typedown/e0327991-0c54-49bd-a8df-5e19e9d8a9de.png)

### npm 的基本使用

#### 初始化

创建一个空目录，然后以此目录作为工作目录 启动命令行工具 ，执行 <mark>`npm init`</mark>

![f1f33dbb-15a7-48e8-94d2-09c10bf74490](file:///C:/Users/26256/Pictures/Typedown/f1f33dbb-15a7-48e8-94d2-09c10bf74490.png)

<mark>`npm init`</mark> 命令的作用是将文件夹初始化为一个『包』， 交互式创建 <mark>package.json</mark> 文件

<mark>package.json</mark> 是包的配置文件，每个包都必须要有 <mark>package.json</mark>

<mark>package.json</mark> 内容示例：

![d5814ee8-015d-4de5-922e-4c4f63ba80a3](file:///C:/Users/26256/Pictures/Typedown/d5814ee8-015d-4de5-922e-4c4f63ba80a3.png)

属性翻译：

```json
{
"name": "1-npm", #包的名字
"version": "1.0.0", #包的版本
"description": "", #包的描述
"main": "index.js", #包的入口文件
"scripts": { #脚本配置
"test": "echo \"Error: no test specified\" && exit 1"
},
"author": "", #作者
"license": "ISC" #开源证书
}
```

初始化的过程中还有一些注意事项：

1. package name ( <mark>包名</mark> ) 不能使用中文、大写，默认值是 <mark>文件夹的名称</mark> ，所以文件夹名称也不能使用中文和大写

2. version ( <mark>版本号</mark> )要求 x.x.x 的形式定义， x 必须是数字，默认值是 1.0.0

3. ISC 证书与 MIT 证书功能上是相同的，关于开源证书扩展阅读http://www.ruanyifeng.com/blog/2011/05/how_to_choose_free_software_licenses.html

4. <mark>package.json</mark> 可以手动创建与修改

5. 使用 <mark>npm init -y</mark> 或者 <mark>npm init --yes</mark> 极速创建 <mark>package.json</mark>

#### 搜索包

搜索包的方式有两种

1. 命令行 『npm s/search 关键字』

2. <mark>网站搜索 </mark>网址是 https://www.npmjs.com/

> 经常有同学问，『我怎样才能精准找到我需要的包？』
> 
> 这个事儿需要大家在实践中不断的积累，通过看文章，看项目去学习去积累

#### 下载安装包

首先，先找到包名，通过<mark>`npm install`</mark> 和<mark> `npm i` </mark>命令安装包

```shell
# 格式
npm install <包名>
npm i <包名>
# 示例
npm install uniq
npm i uniq
```

运行之后文件夹下会增加两个资源

- <mark>`node_modules` 文件夹</mark> 存放下载的包

- <mark>`package-lock.json` 包的锁文件</mark> ，用来锁定包的版本

> 安装 `uniq` 之后， `uniq` 就是当前这个包的一个 <mark>依赖包</mark> ，有时会简称为 <mark>依赖</mark>
> 
> 比如我们创建一个包名字为 A，A 中安装了包名字是 B，我们就说 <mark>B 是 A 的一个依赖包</mark> ，也会说<mark> A 依赖 B</mark>

![b1661d06-f5fe-42bd-8bbe-f1348b7961a3](file:///C:/Users/26256/Pictures/Typedown/b1661d06-f5fe-42bd-8bbe-f1348b7961a3.png)

#### require 导入 npm 包基本流程

1. 在当前文件夹下 `node_modules` 中寻找同名的文件夹

2. 在上级目录中下的 `node_modules` 中寻找同名的文件夹，直至找到磁盘根目录

![98b6a8a4-cfaf-4c4b-b2f5-dffad600f0dd](file:///C:/Users/26256/Pictures/Typedown/98b6a8a4-cfaf-4c4b-b2f5-dffad600f0dd.png)

### 生产环境与开发环境

开发环境是程序员 <mark>专门用来写代码</mark> 的环境，一般是指程序员的电脑，开发环境的项目一般 <mark>只能程序员自己访问</mark>

生产环境是项目 <mark>代码正式运行</mark> 的环境，一般是指正式的服务器电脑，生产环境的项目一般 <mark>每个客户都可以访问</mark>

### 生产依赖与开发依赖

我们可以在安装时设置选项来区分 <mark>依赖的类型</mark> ，目前分为两类：

![123abb54-6160-479a-87fd-a5168fb819fd](file:///C:/Users/26256/Pictures/Typedown/123abb54-6160-479a-87fd-a5168fb819fd.png)

![e822c38c-30c6-4717-9c3f-87edfb234d16](file:///C:/Users/26256/Pictures/Typedown/e822c38c-30c6-4717-9c3f-87edfb234d16.png)

> 举个例子方便大家理解，比如说做蛋炒饭需要 <mark>大米 ， 油 ， 葱 ， 鸡蛋 ， 锅 ， 煤气 ， 铲子</mark> 等
> 
> 其中 <mark>锅 ， 煤气 ， 铲子</mark> 属于开发依赖，只在制作阶段使用
> 
> 而 <mark>大米 ， 油 ， 葱 ， 鸡蛋 </mark>属于生产依赖，在制作与最终食用都会用到
> 
> 所以 <mark>开发依赖</mark> 是只在开发阶段使用的依赖包，而 <mark>生产依赖</mark> 是开发阶段和最终上线运行阶段都用到的依赖包

### 全局安装

我们可以执行安装选项 -g 进行全局安装

```shell
npm i -g nodemon
```

![52c79f95-4e70-4caf-9b2b-e6ff346bf462](file:///C:/Users/26256/Pictures/Typedown/52c79f95-4e70-4caf-9b2b-e6ff346bf462.png)

全局安装完成之后就可以在命令行的任何位置运行<mark> `nodemon` </mark>命令

该命令的作用是 <mark>自动重启 `node` 应用程序</mark> 

![6b142574-7366-4536-9df2-8cee8432d4c1](file:///C:/Users/26256/Pictures/Typedown/6b142574-7366-4536-9df2-8cee8432d4c1.png)

> 说明：
> 
> - 全局安装的命令不受工作目录位置影响
> 
> - 可以通过<mark> `npm root -g` </mark>可以查看全局安装包的位置
> 
> - <mark>不是所有的包都适合全局安装 </mark>， 只有全局类的工具才适合，可以通过 <mark>查看包的官方文档来确定安装方式</mark> ，这里先不必太纠结

#### 修改 windows 执行策略

主要解决nodemon不能运行

#### 环境变量 Path

Path 是操作系统的一个环境变量，可以设置一些文件夹的路径，在当前工作目录下找不到可执行文件时，就会在环境变量 Path 的目录中挨个的查找，如果找到则执行，如果没有找到就会报错

> 补充说明：
> 
> - 如果希望某个程序在任何工作目录下都能正常运行，就应该将该程序的所在目录配置到环境变量 Path 中
> 
> - windows 下查找命令的所在位置
> 
> - - <mark>cmd 命令行</mark> 中执行 <mark>where nodemon</mark>
>   
>   - <mark>powershell命令行</mark> 执行 <mark>get-command nodemon</mark>

### 安装包依赖

在项目协作中有一个常用的命令就是<mark> `npm i` </mark>，通过该命令可以依据<mark> `package.json` </mark>和<mark> `package-lock.json` </mark>的依赖声明安装项目依赖

```shell
npm i
npm install
```

> `node_modules` 文件夹大多数情况都不会存入版本库

这是因为`node_modules`里面的文件很多，在多人协同开发的过程中，`git`仓库压力会很大

### 安装指定版本的包

项目中可能会遇到版本不匹配的情况，有时就需要安装指定版本的包，可以使用下面的命令的

```shell
## 格式
npm i <包名@版本号>
## 示例
npm i jquery@1.11.2
```

### 删除依赖

项目中可能需要删除某些不需要的包，可以使用下面的命令

```shell
## 局部删除
npm remove uniq
npm r uniq
## 全局删除
npm remove -g nodemon
```

### 配置命令别名

通过配置命令别名可以更简单的执行命令

配置 `package.json` 中的<mark> `scripts` </mark>属性

```json
{
.
.
.
"scripts": {
"server": "node server.js",
"start": "node index.js",
},
.
.
}
```

配置完成之后，可以使用别名执行命令

```shell
npm run server
npm run start
```

不过 `start `别名比较特别，使用时可以省略<mark> run</mark>

```shell
npm start
```

> 补充说明：
> 
> - <mark>`npm start` </mark>是项目中常用的一个命令，一般用来启动项目
> 
> - <mark>`npm run` </mark>有自动向上级目录查找的特性，跟<mark> `require` </mark>函数也一样
> 
> - 对于陌生的项目，我们可以通过查看<mark> `scripts` </mark>属性来参考项目的一些操作

## cnpm

### 介绍

cnpm 是一个淘宝构建的<mark> `npmjs.com` </mark>的完整镜像，也称为『淘宝镜像』，[网址](https://npmmirror.com/)

cnpm 服务部署在国内 <mark>阿里云服务器上</mark> ， 可以提高包的下载速度

官方也提供了一个全局工具包 cnpm ，操作命令与 npm 大体相同

### 安装

我们可以通过 npm 来安装 cnpm 工具

```shell
npm install -g cnpm --registry=https://registry.npmmirror.com
```

### 操作命令

![638a0a2c-5bbe-4821-a918-0fa5404f02cd](file:///C:/Users/26256/Pictures/Typedown/638a0a2c-5bbe-4821-a918-0fa5404f02cd.png)

### npm 配置淘宝镜像

用 `npm` 也可以使用淘宝镜像，配置的方式有两种

- 直接配置

- 工具配置

#### 直接配置

执行如下命令即可完成配置

```shell
npm config set registry https://registry.npmmirror.com/
```

#### 工具配置

使用 <mark>nrm</mark> 配置 `npm` 的镜像地址 `npm registry manager`

- 安装 nrm
  
  ```shell
  npm i -g nrm
  ```

- 修改镜像
  
  ```shell
  nrm use taobao
  ```

- 检查是否配置成功（选做）
  检查 `registry` 地址是否为 https://registry.npmmirror.com/ , 如果 <mark>是</mark> 则表明成功
  
  ```shell
  npm config list
  ```

> 补充说明：
> 
> 1. <mark>建议使用第二种方式</mark> 进行镜像配置，因为后续修改起来会比较方便
> 2. 虽然 `cnpm` 可以提高速度，但是 `npm` 也可以通过淘宝镜像进行加速，所以<mark> `npm` 的使用率还是高于 `cnpm`</mark>

![9e5ac5cd-f04b-4f51-bc87-d1212ab8ade1](file:///C:/Users/26256/Pictures/Typedown/9e5ac5cd-f04b-4f51-bc87-d1212ab8ade1.png)

## yarn

### yarn 介绍

yarn 是由 Facebook 在 2016 年推出的新的 Javascript 包管理工具，官方网址：https://yarnpkg.com/

### yarn 特点

yarn 官方宣称的一些特点

- 速度超快：yarn 缓存了每个下载过的包，所以再次使用时无需重复下载。 同时利用并行下载以最大化资源利用率，因此安装速度更快

- 超级安全：在执行代码之前，yarn 会通过算法校验每个安装包的完整性

- 超级可靠：使用详细、简洁的锁文件格式和明确的安装算法，yarn 能够保证在不同系统上无差异的工作

### yarn 安装

我们可以使用 npm 安装 yarn

```shell
npm i -g yarn
```

### yarn 常用命令

![8736b73b-4a4a-4ef1-8ca6-8de6ae4ac401](file:///C:/Users/26256/Pictures/Typedown/8736b73b-4a4a-4ef1-8ca6-8de6ae4ac401.png)

> 思考题：
> 
> 这里有个小问题就是 <mark>全局安装的包不可用</mark> ，yarn 全局安装包的位置可以通过 <mark>yarn global bin</mark>来查看，
> 
> 那你有没有办法使 yarn 全局安装的包能够正常运行？

### yarn 配置淘宝镜像

可以通过如下命令配置淘宝镜像

```shell
yarn config set registry https://registry.npmmirror.com/
```

可以通过<mark> `yarn config list` </mark>查看 `yarn` 的配置项

### npm 和 yarn 选择

大家可以根据不同的场景进行选择

1. 个人项目
   如果是个人项目，<mark>哪个工具都可以</mark> ，可以根据自己的喜好来选择

2. 公司项目
   如果是公司要根据项目代码来选择，可以 <mark>通过锁文件判断</mark> 项目的包管理工具
   
   * `npm` 的锁文件为<mark> `package-lock.json`</mark>
   
   * `yarn` 的锁文件为<mark> `yarn.lock`</mark>

> 包管理工具 <mark>不要混着用，切记，切记，切记</mark>

## 管理发布包

### 创建与发布

我们可以将自己开发的工具包发布到 npm 服务上，方便自己和其他开发者使用，操作步骤如下：

1. 创建文件夹，并创建文件 index.js， 在文件中声明函数，使用 module.exports 暴露

2. npm 初始化工具包，package.json 填写包的信息 (包的名字是唯一的)

3. 注册账号 https://www.npmjs.com/signup

4. 激活账号 （ <mark>一定要激活账号</mark> ）

5. 修改为官方的官方镜像 (命令行中运行<mark> `nrm use npm` </mark>)

6. 命令行下<mark> `npm login` </mark>填写相关用户信息

7. 命令行下<mark> `npm publish` </mark>提交包 ?

### 更新包

后续可以对自己发布的包进行更新，操作步骤如下

1. 更新包中的代码

2. 测试代码是否可用

3. 修改<mark> `package.json` </mark>中的版本号

4. 发布更新
   
   ```shell
   npm publish
   ```

### 删除包

执行如下命令删除包

```shell
npm unpublish --force
```

> 除包需要满足一定的条件，https://docs.npmjs.com/policies/unpublish
> 
> - 你是包的作者
> 
> - 发布小于 24 小时
> 
> - 大于 24 小时后，没有其他包依赖，并且每周小于 300 下载量，并且只有一个维护者

## 扩展内容

在很多语言中都有包管理工具，比如：

![c517cf58-d1ba-4b9a-9d3c-0d12a18ba637](file:///C:/Users/26256/Pictures/Typedown/c517cf58-d1ba-4b9a-9d3c-0d12a18ba637.png)

除了编程语言领域有包管理工具之外，操作系统层面也存在包管理工具，不过这个包指的是『 <mark>软件包</mark> 』

![5186281b-4a62-40d2-bb47-30e4b225e988](file:///C:/Users/26256/Pictures/Typedown/5186281b-4a62-40d2-bb47-30e4b225e988.png)

# nvm

## 介绍

`nvm` 全称<mark> `Node Version Manager`</mark> 顾名思义它是用来管理 node 版本的工具，方便切换不同版本的Node.js

## 使用

nvm 的使用非常的简单，跟 npm 的使用方法类似

### 下载安装

首先先下载 `nvm`，下载地址 https://github.com/coreybutler/nvm-windows/releases，

选择 `nvm-setup.exe` 下载即可（网络异常的小朋友可以在资料文件夹中获取）

### 常用命令

![f94c0a69-7f33-4a84-b01f-cead5ac6b152](file:///C:/Users/26256/Pictures/Typedown/f94c0a69-7f33-4a84-b01f-cead5ac6b152.png)


