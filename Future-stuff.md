# python 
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
Same thing in `generic_get_by_id` or `generic_get_all` under `views.py`  

- having some kind of fool proofness for multiple things
- no more hardcoding!
| e.g utilities.py-> convert_server_class_id_to_name
- get rid of the genericID and replace it with a UNIQUE NAME
- having a json serializer which manages the nested models
```py
class CustomDjangoJSONEncoder(DjangoJSONEncoder):
    def default(self, obj):
        if isinstance(obj, Model):
            # If the object is a Django model, convert it to a dictionary
            data = {}
            for field in obj._meta.get_fields():
                if field.is_relation and field.many_to_one:
                    # Handle foreign key relation
                    related_obj = getattr(obj, field.name)
                    if related_obj is not None:
                        data[field.name] = self.default(related_obj)
                elif not field.is_relation:
                    data[field.name] = getattr(obj, field.name)
            return data
        return super().default(obj)

def to_json_string(obj):
    return json.dumps(obj, cls=CustomDjangoJSONEncoder, indent=4)

```
# Unity
- add the Eventsystem to the canvas.
- remove the map box UnityTile.cs texture2D(0,0) error
- add request header into the server caller
- basic Map box examples
- fail proof when / at the end of urls are missing!


some quick stuff to know if working with canvases in unity

in general: 
be more consistent with names!
have everything written down. even the system for panel switching etc. 
Maybe another structure, more of a feature based folder solution? to prevent cluttering
if something is given in the template like position which is unique to a player, instantiate it/set x,y in the player
another instantiation approach for UI, having a more fluid UI? it flickers annoyingly if the refresh is set to every second...
authentication panel throws error if not first UI component. in case a serveradress UI is being but infront of it.
making the await and async stuff more failproof e.g wrapper??? or having some kind of error message
urls etc. idiot proof e.g forgets to set / at the end or using https instead of http (current template only checks for http)

diverse short tutorials with How to do stuff:
adding a new model
syncing unity python
tcp version of ngrok 
request header stuff for ServerCaller!!!


