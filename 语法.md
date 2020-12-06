# 语法简介
这个语言语法类似于lisp，因为这样可以简化 parser（语法分析）的实现。
设计的这种语言支持可微分编程，也就是最终编译结果是一张计算图，语法在设计上会有所体现。
# 基本概念
## 语句
语句是该语言的语法基本结构，是一个 Generalized List（广义表结构）。
后续介绍的变量的定义，操作的定义，操作的执行都可以看作是语句的具体表现形式。
## 变量
变量的定义被分为两种，可优化变量和不可优化变量。不可优化变量就是普通语言中的变量，可优化变量则可以在运行过程中使用自动微分进行自动调整，使得程序最终的结果不断优化。
同时，该语言是强类型，静态类型语言。
### 不可优化变量的定义
* (defvar var_name< type > init_val) 普通变量
* (defvar var_name< type >[size]) 列表变量
* (defvar var_name< type, type >{}) 字典变量
* (defvar var_name< type, type, ... >()) 结构变量 

不可优化变量的type包括
* int
* float
* double
* string
* list
* dict
* struct

### 可优化变量的定义
* (defopvar var_name<type> init_val) 

可优化变量type包括 
* float 
* double

## 操作
## 操作序列
