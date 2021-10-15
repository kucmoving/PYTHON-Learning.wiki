1.0 Unlimited Arguments *args (can accept any argument)
- def add(*args):
- fro n in args:
- print(n)
- add(n1=5, n2=3)

1.1. example
- def add(n1, n2):
- return n1 + n2
- add(n1=5, n2=3)

2.0 Unlimited Argument *kwargs 可以放入大量INPUT, 但INPUT會變成KEY 及VALUE的字典
- def calculate(**kwargs):
- print(kwargs)
- for key, value in kwargs.item():
- print(key)
- print(value)

2.1 example例子
- def calculate(**kwargs):
- print(kwargs)
- calculate(add=3, multiply=5)
- 結果{'add': 3, 'multiply': 5}

3.0 *args + **kwargs 
- def calculate(n, **kwargs):
- n += kwargs["add"]
- n *= kwargs["multiply"]
- calculate(2, add=3, multiply=5)
- 答案 25
