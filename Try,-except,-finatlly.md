1. try﹕嘗試
- try:
- file = open("a_file.txt")

2. except:如果try 出現...就執行
- except FileNotFoundError:
- file = open("a_file.txt", "w")
- file.write("something")

- except KeyError as error_message:
- print(f"The key {error_message} does not exist.")

3. else: 1或2成功後就執行
- else:
- content = file.read()
- print(content)

4. finally: 最後執行
- finally:
- file.close()
- print("file was closed.")
