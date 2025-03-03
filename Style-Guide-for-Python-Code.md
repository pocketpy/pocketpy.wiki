## 缩进

使用4个空格缩进，不要使用`TAB`。

## 字符串

```python
# 优先使用单引号
s = 'this is a string'

# 除非单引号本身是字符串的一部分
s = "this ' is single quote"
```

## 文档注释

总是使用三引号表示文档注释。

```python

def f():
    """这是一段多行文档注释

    这里是一些内容，文档注释是部分支持markdown的。
    """

def g():
    """这是一段单行的文档注释。"""
```

使用自然语言描述函数的功能，不要枚举每个参数和返回值。

```python
# 正确写法
def add(a: int, b: int):
    """Add two integers `a` and `b`."""

# 错误写法
def add(a: int, b: int):
    """
    @param a, the first arg
    @param b, the second arg
    @return, the result of a+b
    """
```

## 空格

```python
# 在`,`或`:`后面加一个空格
a, b = 1, 2
c = [1, 2, 3]
d = {'key': 'value'}

# 在运算符前后可以加空格
res = 1 + 2
if res < 2: pass
# 也可以选择性的加空格，以表达运算优先级
x = x*2 - 1
hypot2 = x*x + y*y
c = (a+b) * (a-b)

# 在函数的类型注释`:`后面加空格
def f(a: int, b: float): ...
def g() -> int: ...

# 在函数默认值`=`的前后加空格
def f(a: int = 1, b: int | None = None): ...
# 除非对应的函数参数无类型注释，此时不加空格
def f(a=1, b=2): pass

# 以kv参数调用函数时不加空格
print(1, 2, 3, end='', sep=',')
f(a=10, b=20)
```

## 命名

+ 类，`CapitalizedWords`
+ 函数和变量，`lower_case_with_underscores`
+ 常量和枚举，`UPPER_CASE_WITH_UNDERSCORES`或者`CapitalizedWords`
+ 匿名有序变量，`_0`，`_1`，`_2`
+ 丢弃的变量，`_`
+ 部分标准库函数，`lowercase`

以下是一些约定名称：
+ `self`，实例方法的第一个参数
+ `cls`，类方法以及`__new__`的第一个参数

### 使用缩写

只在临时变量和内部实现中使用缩写。

缩写最好是约定俗成的名称，包含原始词汇的主要音节，且一眼看去能无歧义的对应原始词汇。

* `context` -> `ctx` (✔)
* `temporary` -> `tmp` (✔)
* `distribution` -> `dist` (✔)
* `visited` -> `vis` (❌)


```python
# 错误做法：在公开的函数参数中缩写
def some_pub_fn(ctx, req_id, data):
    pass

# 正确做法
def some_public_function(context, request_id, data):
    pass
```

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

### 尽量不要和内置变量同名

```python
# 错误做法，和`builtins.map`重名
map = [[1, 2, 3], [4, 5, 6]]
# 错误做法，和`builtins.type`重名
type = some_thing.type
```

### 内部函数和类

使用单下划线`_`开头表示一个内部函数，永远不要使用双下划线`__`开头（除非是magic method）。

```python
def _internal_func():
    """This is an internal function."""

class _InternalClass:
    def _internal_f(self): pass
```

## 导入包

1. 先导入标准库的包
2. 再导入依赖的第三方库的包
3. 最后导入当前项目的包

```python
from typing import Any
from collections import deque

from array2d import array2d

from ..utils import logger
```

## 编码相关

对`None`的判断使用`is not`，不要对`True`和`False`做判断。

```python
# 正确写法
if x is not None: pass

# 错误写法
if x != None: pass

# 正确写法
x = True
if x: pass
if not x: pass

# 错误写法
if x == True: pass
if x is True: pass
if x != False: pass
```

if语句的表达式隐式调用了`bool`转换，可以用来判断容器是否为空。

```python
not_empty_list = [1]
not_empty_string = '1'
truth = True

if not_empty_list:
    print('true value')

if not_empty_string:
    print('true value')

if truth:
    print('true value')

# 也可以显式判空
if len(not_empty_list) > 0: pass
```

## 参考

https://peps.python.org/pep-0008/