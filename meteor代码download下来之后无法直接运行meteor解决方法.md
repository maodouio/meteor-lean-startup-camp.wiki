代码download下来之后直接运行meteor会报错，无法启动server，在server正常启动之前需要做这些修改：

1. 增加这个文件：

.meteor/release
文件内容：
METEOR@1.0.3.1

2. meteor add platform
