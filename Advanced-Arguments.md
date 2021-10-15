1. Arguments with Default Values # 可以只放入一個argument **kwargs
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