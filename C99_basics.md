# 宏
* `#define UNUSED(V) ((void) V)  /* 对于有返回值的函数，调用时是没有使用它的返回值，编译器会给出一个警告。通过用void强制转换一下，则明确告诉编译器不使用返回值，可消除编译器警告。*/` 
* `#define UNUSED(V) ((V) = (V)) /* 避免未使用变量的编译器警告 */` 

# C99 Declaration Keywords
## Storage-class specifiers
在一个声明语句中最多允许出现一个存储类型描述符
* `extern : 默认修饰符, 用于函数声明，表示"具有外部链接的标识符", 这类函数可用于任何程序文件；用于变量声明, 表示该变量在其他单元中已定义。`
* `typedef : 提供句法便利性，用于声明带语义的数据类型名称，来替代系统默认的基本类型名称、数组类型名称、指针类型名称与用户自定义的结构型名称、共用型名称、枚举型名称等 `[示例](http://c.biancheng.net/view/298.html)
* `static : 声明变量的存储生命周期`
* `auto : `
* `register : `


# Callback 函数语法

# 附录
* [C99标准草案](http://www.open-std.org/jtc1/sc22/WG14/www/docs/n1256.pdf)

