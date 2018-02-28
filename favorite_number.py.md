> import json
'''读取json文件并结合异常处理'''
> def get_stored_number():
> 	filename = 'favorite_number.json'
> 	try:
> 		with open(filename) as f_obj:
> 			number = json.load(f_obj)
> 	except FileNotFoundError:
> 		return None
> 	else:
> 		return number
'''写入json文件'''
> 	
> def get_new_number():
> 	number = input("Please enter your favorite number: ")
> 	filename = 'favorite_number.json'
> 	with open(filename, 'w') as f_obj:
> 		json.dump(number, f_obj)
> 	return number

> def guess_number():
> 	number = get_stored_number()
> 	if number:
> 		print("I know your favorite number is " + number)
> 	else:
> 		number = get_new_number()
> 		print("I know your favorite number is " + number)

> guess_number()
