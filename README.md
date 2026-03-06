import inspect

def analyser(func):
    print(f"analyzing: {func.name}")
    
    signature = inspect.signature(func)
    
    for name, param in signature.parameters.items():
        if param.kind == param.POSITIONAL_OR_KEYWORD:
            if param.annotation != param.empty:
                type = param.annotation.name
            else:
                type = "type not yet"
            
            print(f"name: {name}, type: {type}")
def myFunction(name1: type, name2: type, name3: type):
    pass
analyser(myFunction)
