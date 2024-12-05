
## 命名规范

+ 类，`CamelCase`
+ 函数和变量，`snake_case`
+ 常量和枚举，`UPPER_CASE`或者`CamelCase`
+ 匿名索引变量，`_0`，`_1`，`_2`
+ 丢弃的变量，`_`

### 使用缩写

缩写的使用需要「正确」且「合适」。缩写最好是约定俗成的名称，包含原始词汇的主要音节，且一眼看去能无歧义的对应原始词汇。

* `context` -> `ctx` (✔)
* `temporary` -> `tmp` (✔)
* `distribution` -> `dist` (✔)
* `visited` -> `vis` (❌)

### 使用准确的词汇

命名应该表达「准确」的含义，尤其是存在多个近义词时。

例如`count`, `size`, `length`都具有个数的含义，但侧重点不同。

+ `count`，表示计数的结果
+ `length`，表示容器的元素个数
+ `size`，表示对象占用的字节数

```python
s = 'aaabc⭐'
count = s.count('a')
length = len(s)
size = len(s.encode())

print(f"{s!r}的长度是{length}，大小为{size}字节，包含{count}个字符'a'")
# 'aaabc⭐'的长度是6，大小为8字节，包含3个字符'a'
```

### 使用专业的词汇

+ 描述游戏道具的数量：`quantity` 好于 `item_count`
+ 描述网格的数量：`area`（面积）好于 `grid_count`