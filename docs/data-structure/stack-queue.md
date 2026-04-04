# 栈与队列

## 栈

栈是限定仅在表尾进行插入和删除操作的线性表。栈是一种后进先出（LIFO）的数据结构。

### 顺序栈

```cpp
typedef struct {
    ElemType data[MAXSIZE];
    int top;
} SqStack;

void InitStack(SqStack &S) {
    S.top = -1;
}

bool Push(SqStack &S, ElemType x) {
    if (S.top == MAXSIZE - 1) return false;
    S.data[++S.top] = x;
    return true;
}

bool Pop(SqStack &S, ElemType &x) {
    if (S.top == -1) return false;
    x = S.data[S.top--];
    return true;
}
```

### 栈的应用

1. **函数调用**：保存返回地址、局部变量
2. **表达式求值**：中缀表达式转后缀表达式
3. **括号匹配**：检验括号是否配对
4. **迷宫求解**：深度优先搜索

## 队列

队列是限定在表尾进行插入、在表头进行删除操作的线性表。队列是一种先进先出（FIFO）的数据结构。

### 循环队列

```cpp
typedef struct {
    ElemType data[MAXSIZE];
    int front, rear;
} SqQueue;

void InitQueue(SqQueue &Q) {
    Q.front = Q.rear = 0;
}

bool EnQueue(SqQueue &Q, ElemType x) {
    if ((Q.rear + 1) % MAXSIZE == Q.front) return false;
    Q.data[Q.rear] = x;
    Q.rear = (Q.rear + 1) % MAXSIZE;
    return true;
}

bool DeQueue(SqQueue &Q, ElemType &x) {
    if (Q.front == Q.rear) return false;
    x = Q.data[Q.front];
    Q.front = (Q.front + 1) % MAXSIZE;
    return true;
}
```

### 队列的应用

1. **层次遍历**：二叉树的层序遍历
2. **缓存机制**：滑动窗口
3. **任务调度**：进程调度、打印机队列
