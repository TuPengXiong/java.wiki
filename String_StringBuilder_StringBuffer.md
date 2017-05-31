# String StringBuilder StringBuffer源码分析
## 源码
1. [String 源码](String-code)
1. [StringBuilder](StringBuilder-code)
1. [StringBuffer](StringBuffer-code)

## 代码分析

* String 
```
private final char value[];
使用关键词final,一旦赋值，不可改变，
所以说每次String与String之间的操作都会产生一个新的对象，占用内存，效率低
```
* StringBuffer
```
StringBuffer 大量使用synchronized关键词，线程同步安全，相对来说占用资源大一点
StringBuffer 存值时 使用父类AbstractStringBuilder的 char[] value;值可变
```
* StringBuilder
```
StringBuilder与StringBuffer 源码大致一致
只是没有使用关键词synchronized，所以线程不安全，执行速度快
StringBuilder存值时使用父类AbstractStringBuilder的 char[] value;值可变
``` 
## 总结
1. 如果要操作少量的数据用 = String
1. 单线程操作字符串缓冲区 下操作大量数据 = StringBuilder
1. 多线程操作字符串缓冲区 下操作大量数据 = StringBuffer