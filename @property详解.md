## 1、@property 的本质是什么？
```
@property = ivar + getter + setter;
```
下面解释下：
```
“属性” (property)有两大概念：ivar（实例变量）、存取方法（access method ＝ getter + setter）。
```
“属性” (property)作为 Objective-C 的一项特性，主要的作用就在于封装对象中的数据。 Objective-C 对象通常会把其所需要的数据保存为各种实例变量。实例变量一般通过“存取方法”(access method)来访问。
例如下面这个类：
```
//.h
@interface IFXPerson : NSObject

@property NSString *name;
@property NSUInteger age;

@end

//.m
#import "IFXPerson.h"

@implementation IFXPerson

@end
```
