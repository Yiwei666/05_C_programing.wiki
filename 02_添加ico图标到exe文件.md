
# 1. 添加ico图标到exe文件

### 1. 使用windres命令将ICO文件嵌入到可执行文件中

在MinGW-W64编译器中，可以使用windres命令将ICO文件嵌入到可执行文件中。下面是使用windres的具体步骤：


* 准备ICO文件：首先，确保你有一个ICO格式的图标文件，该文件将用作程序的图标。确保ICO文件的大小为16x16像素或32x32像素，并记下ICO文件的路径。

* 创建资源文件：创建一个文本文件，例如`resources.rc`，用于定义资源，包括ICO图标。在文件中，添加以下内容：
```
1 ICON "path/to/your_icon.ico"
```

- 同级目录下ico文件的例子

```
1 ICON "myicon.ico"   
```
将path/to/your_icon.ico替换为ICO文件的实际路径。


* 生成对象文件：使用windres命令将资源文件编译为对象文件。运行以下命令：

```
windres resources.rc -o resources.o
```
这将生成一个名为resources.o的对象文件，其中包含ICO图标的资源。


* 编译代码：使用g++编译你的C++代码，并将之前生成的对象文件链接到可执行文件中。运行以下命令：

```
g++ -o your_executable.exe your_code.cpp resources.o
```
这将编译你的代码，并将ICO图标资源嵌入到生成的可执行文件中。


* 现在，重新启动程序，应该显示你指定的ICO图标。

请注意，以上步骤是基于MinGW-W64编译器和Windows环境下的操作。在其他操作系统或编译器上，命令可能会有所不同，请查阅相应的文档或参考特定编译器的使用说明。


PNG转ico在线网站：[https://png2icojs.com/zh/](https://png2icojs.com/zh/)   
ico图像在线下载网站：[https://www.iconfinder.com/](https://www.iconfinder.com/)

ico在线下载网址：[https://www.iconfinder.com/](https://www.iconfinder.com/)
