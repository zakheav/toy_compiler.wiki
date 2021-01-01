# 运行时（runtime）
runtime就是在运行编译生成的各个op_subgraph，同时串接形成最终完整计算图的过程。
## op_subgraph内部的串接
op_subgraph表示的是一个op的计算逻辑，由于拥有控制流，需要根据实际的计算过程把各个basic block串接起来。
## op_subgraph之间的串接
op_subgraph之间根据op的调用关系进行串接。