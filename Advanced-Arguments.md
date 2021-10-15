1. Arguments with Default Values # 可以只放入一個argument
- def my_function(a=1, b=2, c=3):
- do a
- do b
- do c
- my_function(b=5)

2. Unlimited Arguments *args (can accept any argument)
- def add(*args):
- fro n in args:
- print(n)
- add(n1=5, n2=3)

2.1. example
- def add(n1, n2):
- return n1 + n2
- add(n1=5, n2=3)

3. Unlimited Argument *kwargs 可以放入大量INPUT, 但INPUT會變成KEY 及VALUE的字典
- def calculate(**kwargs):
- print(kwargs)
- for key, value in kwargs.item():
- print(key)
- print(value)

3.1 example例子
- def calculate(**kwargs):
- print(kwargs)
- calculate(add=3, multiply=5)
- 結果{'add': 3, 'multiply': 5}