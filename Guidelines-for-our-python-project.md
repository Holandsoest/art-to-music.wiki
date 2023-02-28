# Coding guidelines  

1. These are ***not rules*** they are **Guidelines** so if in a certain place it does not make sense to use them, then don't.  
Example: You are using a library that uses PascalCase to define variables then try to keep your code understandable, but try to keep the `main.py` as clean as possible.  
To reiterate: The guidelines are not here to tell you right from wrong. It just looks nice if everyone works in a similar style.  
2. Use common sense.  
3. Follow the naming conventions for python *See this document.*  
3. Do not trash the `main.py` *See this document.*  
4. Adhere to [Semantic Versioning](https://semver.org/) or stay clear of adding version numbers everywhere  
5. Spend time thinking about readability.
6. Use comments and [short scopes](https://www.w3schools.com/python/python_scope.asp) to keep your code clear. *Making a gigantic mess inside a small scope is infinitely better then documentation alltogether.*  

## Naming conventions

Source: [Complete style guide](https://peps.python.org/pep-0008/#prescriptive-naming-conventions)  
Note: In python naming conventions are all over the place so just try to stick to this as is possible, but sometimes it will be impossible  

If you don't know what they are you can click the linky  
- [Classes](https://www.w3schools.com/python/python_classes.asp) Use PascalCase  
- [functions]() Use snake_case  
- [variables]() Use snake_case  
- [file names]() Use snake_case  
- [directories]() Use snake_case  

### Examples of cases  

- PascalCase *ExampleOfPascalCase*  
- camelCase *exampleOfCamelCase*  
- snake_case *example_of_snake_case*  
- kabab-case *example-of-kabab-case*  

## How to not trash the `main.py`  

Source: https://stackoverflow.com/questions/2349991/how-do-i-import-other-python-files  
or learn about [modules](https://www.w3schools.com/python/python_modules.asp).  

### Your program: `filename_example.py`  

> *`import` the libraries you need here. Whenever your script gets loaded it loads those dependencies to. This example does not use any libaries.*  
>  
> `def bake_eggs_and_spam(name_of_the_cook):`  
> `    print (name_of_the_cook + ' is baking eggs and spam.')`  
>
> `if __name__ == "__main__":`  
> `    print('This only runs if this example is run as the "__main__"')`  
> `    print('This runs if we press play on this file, otherwise it does not.')`  
> `    print('Place your demo here.')`  
>
> `    bake_eggs_and_spam(name_of_the_cook = 'Koen')`  
> `    # NOTE: Adding the variable with an equals helps to make the code more clear in this case`  

### `main.py` We try to keep this as clean and clear as possible  

> `import filename_example` Import your program  *you can also `import` x `as short_name` and then call them like `short_name.bake_eggs_and_spam(name_of_the_cook = 'Jacob')`*  
> `if __name__ == "__main__":`  
> `    filename_example.bake_eggs_and_spam(name_of_the_cook = 'Jacob')`  
