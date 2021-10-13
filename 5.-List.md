List 可以隨意修改引用

組成list
1. 手動組成表格	fruits = [“變數1”, “變數2”, “變數3”]
2. 文字變表格	txt = "welcome to the jungle"
                x = txt.split()
抽出並使用
1. 指定項目	print(fruits[0])
2. 指出項目量	print(len(fruits))
3. 指出倒數	print(fruits[-1])
4. 隨機指出	random.chocie(fruits)
5. 指出表內位置	x = fruits.index(“cherry”)

進行修改
1. 再定義修改	fruits[1] = “berry”
2. 進行附加	fruits.append(“berry”)
3. 進行多項附加	fruits.extend([“berry”, “pineapple”])
4. 進行移除	Fruits.remove(“berry)

list轉成文字
字元加符號出現
“,”.join	myTuple = ("John", "Peter", "Vicky")
                x = "#".join(myTuple)
                print(x)
                John#peter#vicky

Nested list
指出nested list print(dirty_dozen[0][1])
