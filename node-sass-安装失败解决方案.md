##[参考](https://github.com/luqin/blog/issues/9)
[Binary configuration parameters](https://github.com/sass/node-sass#binary-configuration-parameters)Binary configuration parameters

### 一、下载对应平台二进制文件

node-sass 3.4.2 版本二进制文件下载地址：[https://github.com/sass/node-sass/releases/tag/v3.4.2](https://github.com/sass/node-sass/releases/tag/v3.4.2)

win32-x64-14 ：[https://github.com/sass/node-sass/releases/download/v3.4.2/win32-x64-14_binding.node](https://github.com/sass/node-sass/releases/download/v3.4.2/win32-x64-14_binding.node)

linux-x64-14：[https://github.com/sass/node-sass/releases/download/v3.4.2/linux-x64-14_binding.node](https://github.com/sass/node-sass/releases/download/v3.4.2/linux-x64-14_binding.node)

###二、设置环境变量

安装时执行：

```
set SASS_BINARY_PATH=文件地址
```

###三、检查
```
# for windows
echo %SASS_BINARY_PATH%
```
