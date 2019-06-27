Welcome to the summarize wiki!

## 缘由，由 float a=0.1f float b=0.1f  a==b??? 引起的血案!

首先-128-127的缓存只对Integer.valueof()起作用,超过这个范围（eg:Integer i=128）就会在堆里开辟一块新的地址存放，而 Integer i2=new Integer(any number)始终会在堆里开辟一块新的地址。
而float,double却没有缓存的概念，因此得出结论===》数据类型的赋值都是放在栈里，而包装类的赋值（valueof,new）都是放在堆里，但是Integer的valueof有点特殊，因为有个缓存范围。
