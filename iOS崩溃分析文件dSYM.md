iOS应用发生崩溃后，从第三方统计软件一般能获得如下格式的统计信息，里面有一大堆地址信息，如下图：
![](http://answerhuang.bj.bcebos.com/blog/errorInfo.png)

因此，如何根据这些信息来分析？例如，如下一行：
```
0x000db142 0xb1000 + 172354
```
其实该行的意思即故障发生在地址“0x000db142”。如果将“172354”转换成16进制，则等于“0x2a142”，所以能看出，其实“0x000db142”等于“0xb1000 + 172354”。其中，“0x000db142”是该内存段的基地址，而“172354”是在该基地址上的偏移量。

还有另外一个问题，就是程序源码发生修改以后，都可能导致编译后的二进制包里的地址以及装配后的地址发生变化，因此每次编译对应的地址信息是一一对应的。也就是说，一个编译版本上的地址跟另外一个编译版本上的地址就算相同页没有检索意义。所以，苹果提供了一种叫做dSYM的文件，每次build发布以后都会生成一个这样格式的文件，如果发生崩溃，则根据统计拿到的地址信息，需要利用工具配合本次的dSYM文件进行故障定位，从而准确地定位到对应的类和方法内的具体代码行。

这里有一篇文章详细讲述了如何进行上述工作，并且还提供了一个小程序用来转换定位：

[dSYM 文件分析工具](http://answerhuang.duapp.com/index.php/2014/07/06/dsym_tool/)

其对应开源代码位于：

[https://github.com/answer-huang/dSYMTools](https://github.com/answer-huang/dSYMTools)

另外还有一些国内外相关文章，有兴趣可以深入研究：

[iOS应用崩溃日志分析](http://www.cocoachina.com/ios/20130725/6677.html)

[iOS 崩溃日志分析](http://blog.csdn.net/my_programe_life/article/details/50686174)

[dSYM 文件分析工具](http://www.cocoachina.com/ios/20141219/10694.html)

[My App Crashed, Now What? – Part 1](http://www.raywenderlich.com/10209/my-app-crashed-now-what-part-1)

[My App Crashed, Now What? – Part 2](http://www.raywenderlich.com/10505/my-app-crashed-now-what-part-2)

[Overview of iOS Crash Reporting Tools: Part 1/2](http://www.raywenderlich.com/33669/overview-of-ios-crash-reporting-tools-part-1)
