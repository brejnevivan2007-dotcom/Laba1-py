def simple_inspect(func):
    code = func.code
    all_args = code.co_varnames[:code.co_argcount]
    pos_count = code.co_argcount - (len(func.defaults) if func.defaults else 0)
    
    return {
        'function_name': func.name,
        'positional_arguments': all_args[:pos_count],
        'keyword_arguments': all_args[pos_count:]
    }
