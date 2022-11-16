# 无法启动
## 报错为：Exception in thread "main" java.lang.ExceptionInInitializerError。
该问题是由于程序支持外部python脚本插件，使用的jython包需要引用java.lang中调用反射api的包。参考了[how-to-solve-inaccessibleobjectexception](https://stackoverflow.com/questions/41265266/how-to-solve-inaccessibleobjectexception-unable-to-make-member-accessible-m)这个讨论。

尝试以下命令执行即可运行
```shell
java -jar CTFCrackTools.jar --add-opens java.base/java.lang=ALL-UNNAMED
```