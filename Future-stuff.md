utilities.py => search_object_by_attribute  (Does work!)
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

- having some kind of fool proofness for multiple things
- no more hardcoding!
- having a json serializer which manages the nested models