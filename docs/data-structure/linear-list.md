# 线性表

## 基本概念

线性表是最基本、最简单、也是最常用的一种数据结构。线性表是n个具有相同特性的数据元素的有限序列。

## 线性表的顺序存储

线性表的顺序存储又称顺序表，它是用一组地址连续的存储单元依次存储线性表中的数据元素。

```cpp
#define MAXSIZE 100

typedef struct {
    ElemType data[MAXSIZE];
    int length;
} SqList;
```

## 线性表的链式存储

线性表的链式存储又称单链表，它是指通过一组任意的存储单元来存储线性表中的数据元素。

```cpp
typedef struct LNode {
    ElemType data;
    struct LNode *next;
} LNode, *LinkList;
```

## 常见操作

### 插入操作

在第i个位置插入元素e：

```cpp
bool ListInsert(SqList &L, int i, ElemType e) {
    if (i < 1 || i > L.length + 1) return false;
    if (L.length >= MAXSIZE) return false;
    for (int j = L.length; j >= i; j--) {
        L.data[j] = L.data[j-1];
    }
    L.data[i-1] = e;
    L.length++;
    return true;
}
```

### 删除操作

删除第i个位置的元素：

```cpp
bool ListDelete(SqList &L, int i, ElemType &e) {
    if (i < 1 || i > L.length) return false;
    e = L.data[i-1];
    for (int j = i; j < L.length; j++) {
        L.data[j-1] = L.data[j];
    }
    L.length--;
    return true;
}
```
