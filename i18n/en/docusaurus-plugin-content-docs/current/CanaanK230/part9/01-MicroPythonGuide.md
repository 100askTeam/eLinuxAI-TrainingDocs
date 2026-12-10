---
sidebar_position: 1
---
# MicroPython basics

**MicroPython** One. **Python 3 interpreter for the light version** It allows us to control the Python language in single-chip or SOC.

> You can think of it as "Python running on a chip".



## 1. Basic Data Types and Operators {#1基础数据类型与运算符}

| Type    | Sample value                     | Description                     |
| ------- | -------------------------- | ------------------------ |
| `int`   | `10`, `-5`, `0xFF`         | Integer (decimal, hexadecimal) |
| `float` | `3.14`, `-2.5`             | Floating-point number                   |
| `bool`  | `True`, `False`            | Boolean value                   |
| `str`   | `'hello'`, `"world"`       | String                   |
| `bytes` | `b'abc'`, `bytes([65,66])` | Byte data                 |
| `list`  | `[1, 2, 3]`                | Table (array)             |
| `tuple` | `(1, 2)`                   | Metagroup                     |
| `dict`  | `{'a': 1, 'b': 2}`         | Dictionary (key-value pairs)           |

**Arithmetic operator**

```
a = 10
b = 3
print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.333...
print(a // b)  # 3（(Expurgations)
print(a % b)   # 1 (surplus)
print(a ** b)  # 1000 (multiplied)
```

**Relational operators (comparison)**

```
print(a == b)  # False
print(a != b)  # True
print(a > b)   # True
print(a < b)   # False
print(a >= b)  # True
print(a <= b)  # False
```

**Logical operator**

```
x = True
y = False

print(x and y)  # False
print(x or y)   # True
print(not x)    # False
```

**Valuation operator**

```
a = 5
a += 2  # a = a + 2
print(a)  # 7

a *= 3
print(a)  # 21

a //= 4
print(a)  # 5
```

**Bit operator (for underlying hardware control)**

```
x = 0b1010  # 10
y = 0b1100  # 12

print(bin(x & y))  # 0b1000 (by bit and)
print(bin(x | y))  # 0b1110 (by bit or)
print(bin(x ^ y))  # 0b0110 (or by position)
print(bin(~x))     # -0b1011 (reverse byte-by-byte)
print(bin(x << 1)) # 0b10100 (left shift)
print(bin(y >> 2)) # 0b11 (right shift)
```

**Member operator (usually used for strings, lists, dictionary, etc.)**

```
letters = ['a', 'b', 'c']
print('a' in letters)     # True
print('d' not in letters) # True

text = "hello"
print('e' in text)        # True
```

**Type judgment**

```
a = 123
print(type(a))         # <class 'int'>

s = "MicroPython"
print(isinstance(s, str))  # True
```

## 2. String {#2字符串}

**Definition and basic use of strings:**

```
s1 = "hello"
s2 = 'world'
s3 = "MicroPython"

print(s1)            # Output: hello
print(s1 + " " + s2) # 拼接: hello world
print(len(s3))       # Length: 11
```

**String index and slice:**

```
msg = "MicroPython"

print(msg[0])     # M (first character)
print(msg[-1])    # n (last character)
print(msg[0:5])   # Micro (slices, index 0 to 4)
print(msg[5:])    # Python (index 5 to end)
print(msg[::-1])  # Reversed string: nohtyPorcim
```

**String formatting:**

1. Use `%`：

```
name = "Alice"
age = 25
print("Name: %s, Age: %d" % (name, age))
```

2. Use `str.format()`

```
temp = 36.6
print("体温是 {:.1f}℃".format(temp))  # 保留1位小数
```



**Common string methods:**

```
text = "  hello MicroPython!  "

print(text.strip())        # Remove the beginning and end spaces
print(text.lower())        # All lowercase
print(text.upper())        # All capitalized
print(text.replace("Micro", "Mini"))  # 替换单词
print(text.find("Python")) # 查找子串位置
print(text.startswith("  h"))  # 是否以 "  h" 开头
print(text.endswith("!  "))    # 是否以 "!  " 结尾
```

**String splitting and assemble:**

```
data = "temp,humidity,pressure"

parts = data.split(",")    # 拆分成列表
print(parts)               # ['temp', 'humidity', 'pressure']

joined = "-".join(parts)   # 用 - 连接
print(joined)              # temp-humidity-pressure
```

**String:**

```
msg = "OKK123"

for ch in msg:
    print(ch)  # Output one character at a time
```

**Character string turn numbers and judgment:**

```
s = "123"
if s.isdigit():
    num = int(s)
    print(num + 10)  # 133

f = "3.14"
if f.replace('.', '', 1).isdigit():
    print(float(f) * 2)  # 6.28
```



## 3. The Judgement of the Sentence {#3判断语句}

Infrastructure:

```
x = 10

if x > 5:
    print("x 大于 5")
```

`if-else` Example

```
light = "green"

if light == "red":
    print("停下")
else:
    print("可以通行")
```

`if-elif-else` Multi-branch judgment

```
temp = 38.5

if temp < 35:
    print("体温过低")
elif temp >= 35 and temp <= 37.5:
    print("体温正常")
else:
    print("体温偏高")

```

Nested judgement statement

```
x = 12
y = 5

if x > 10:
    if y > 3:
        print("x 和 y 都大于阈值")
    else:
        print("x > 10，但 y 不满足")
```

Boolean combination

```
is_day = True
has_motion = False

if is_day and has_motion:
    print("开启录像")
else:
    print("不需要录像")
```



## 4. Cyclic sentences {#4循环语句}

**`for` Basic use of the cycle**

```
for i in range(5):
    print("当前 i =", i)
```

`range(5)` Generated: 0, 1, 2, 3, 4 (excluding 5)



**Custom Start Value and Step Length**

```
for i in range(2, 10, 2):
    print(i)
```

 Output: 2, 4, 6, 8



 **Go through a list or string**

```
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print("喜欢", fruit)

word = "Hi!"
for c in word:
    print(c)
```



`while` Basic use of the cycle

```
count = 0
while count < 3:
    print("count =", count)
    count += 1
```



**`break` and `continue` Control**

```
for i in range(10):
    if i == 5:
        break
    print(i)
```

`break`: early end of cycle

Output 0-4, jumps out at 5



```
for i in range(5):
    if i == 2:
        continue
    print(i)
```

`continue`: Skip this loop

 Output 0, 1, 3, 4, skipped 2



**Nested loop (two loops)**

```
for i in range(3):
    for j in range(2):
        print("i =", i, ", j =", j)
```



## 5. Function {#5函数}

**Basic function definition and call**

```
def say_hello():
    print("你好，MicroPython！")

# Call function
say_hello()
```



**Functions with parameters**

```
def greet(name):
    print("你好，" + name + "!")

greet("小明")
greet("小红")
```



**Function with return value**

```
def add(a, b):
    return a + b

result = add(3, 5)
print("加法结果是：", result)
```



**Functions with default parameters**

```
def blink(times=3):
    for i in range(times):
        print("LED 闪烁一次")

blink()         # Default 3 times
blink(5)        # Flashes 5 times
```



**Function returns multiple values**

```
def min_max(a, b):
    return min(a, b), max(a, b)

low, high = min_max(3, 8)
print("最小值:", low)
print("最大值:", high)
```



## 6. Classes and inheritance {#6类与继承}

**Defining classes and creating objects**

```
class Person:
    def __init__(self, name):
        self.name = name

    def say_hello(self):
        print("你好，我是", self.name)

# Creating an object
p1 = Person("100ASK")
p1.say_hello()
```

`__init__()` The constructor function is called automatically when an object is created.



**Add multiple properties and methods**

```
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        print(self.name, "汪汪叫！")

    def get_info(self):
        return f"名字: {self.name}, 年龄: {self.age} 岁"

dog1 = Dog("小黑", 3)
dog1.bark()
print(dog1.get_info())
```



**Succession of the class**

```
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print(self.name, "发出声音")

# Dog Inherit Animal
class Dog(Animal):
    def speak(self):
        print(self.name, "说：汪汪！")

# Cat Inherit Animal
class Cat(Animal):
    def speak(self):
        print(self.name, "说：喵喵~")

dog = Dog("旺财")
cat = Cat("咪咪")

dog.speak()
cat.speak()
```

The child class can overwrite the parent class by a method (also via `super()` Parent Class Method



**Use `super()` Inherit parent constructor**

```
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # Calling the parent class constructor
        self.breed = breed

    def show_info(self):
        print("名字:", self.name, ", 品种:", self.breed)

dog = Dog("来福", "哈士奇")
dog.show_info()
```

