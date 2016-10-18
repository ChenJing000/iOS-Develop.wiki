iOS10字体随着手机系统的字体改变，当我们手机系统字体改变以后，我们的app的lable也会跟着一起变化；

之前的app在iOS9上面运行字体显示是没问题的，当手机更新了iOS10以后，有的界面，出现字体显示不全，
其实iOS10提供了适配的方法：

### 1、UIButton显示不全，加上sizeToFit 就可以解决
```   
[methodBtn sizeToFit];
```

### 2、UILable 显示不全，iOS10提供一个属性adjustsFontForContentSizeCategory
 = YES来设置
```
myLable.adjustsFontForContentSizeCategory
 = YES
```

### 3、调整字号
采用减小字体的办法，如下是一个推荐做法（乘以17除以17.5）:
```
先判断是否是iOS 10以上，如果是则：
CGFloat fontSize = fontSize * 17 / 17.5;
```

相关文章：
[iOS10字体不适配](http://blog.csdn.net/qearlyu/article/details/52576280)
[解决IOS10字体适配问题](http://www.jianshu.com/p/737c53c7fd4a)