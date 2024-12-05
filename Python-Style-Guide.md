
## 命名规范

### 使用缩写
1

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
