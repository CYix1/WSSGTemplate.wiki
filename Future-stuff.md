utilities.py => search_object_by_attribute 
```py
def search_object_by_attribute(server_class, **kwargs):
    try:
        return server_class.objects.get(**kwargs)
    except Exception as e:
        print(f"Error while retrieving {server_class.__name__} with attributes {kwargs}\n", e)
        return None
usage:
player = search_object_by_attribute(Player, name='test')
```

having some kind of fool proofness e.g no await for async functions for example websocket send_message_methods
```py
def ensure_awaited(func):
    if not asyncio.iscoroutinefunction(func):
        return func

    @functools.wraps(func)
    async def wrapper(*args, **kwargs):
        return await func(*args, **kwargs)

    return wrapper
@ensure_awaited
async def example_async_function():
    await asyncio.sleep(1)
    return "Done"


```