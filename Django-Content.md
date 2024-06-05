# Python
## Filestructure

```
django_part
- WSSGTemplate  #your main code
  - migrations  #migrations by django 
  - rest_scripts #main rest scripts
    - urls_rest.py #the urls to method mapping
    - views.py # method for generic get, set, getall
      //not all files but these systems are available
    - Friendship
    - Guild 
    - Inventory
    - Leaderboard
    - Lobby
    - Player
    - Tic-Tac-Toe
  - websocket_scripts #main websocket scripts
    - consumers_basic.py # basic implentation of a consumer
    - consumers_basic_layer # consumer with channel support and functions for the template
    //not all files but these systems are available
    - chat
    - leaderboard
    - Tic-Tac-Toe/Lobby
  - NetworkAnalyser.py #using if some network analysis should be done... just an example (in the PrintHTTPRequestMiddleware in asgi.py)
  - models.py   #database structure
- django_part   #overall setting used by django
  -  asgi.py # some asgi specific settings
  -  settings.py #django and custom settings
- ServerClasses #enum 
- db.sqlite3    #database 
```

All not mentioned files do not need to be edited and can be ignored (I think? #TODO )

## Routing
The requests goes the following way:
1. url (e.g localhost or the static domain)
2. It then goes through the different middlewares in ˋdjango_part/django_part/settings.py` -> MIDDLEWARE
3. `django_part/django_part/asgi.py` -> application
 which means that depending on the protocol (http, https, ws)
 it goes to either `django_part/django_part/urls.py` or `django_part/WSSGTemplate/websocket_scripts/routing.py`
4. depending on the urls/routing patterns it maps the respective url to the methods.
5. Methods 
6. Response


```
python .\manage.py runserver      #run server 
python .\manage.py makemigrations #changes use this first 
python .\manage.py migrate        #then use this command
```

#Template Settings (Python)
Under `django_part/django_part/settings.py`

```py
#subdomain and tokens are STRINGS
subdomain_ngrok = #COPY THE STATIC URL FROM NGROK
token_ngrok = #COPY AUTHTOKEN FROM NGROK 
subdomain_serveo = #COPY THE STATIC USED IN THE SERVEO COMMAND
network_print = # True/False if one wants to analyse a little bit of the traffic!
use_ngrok = #True/False If automatic tunnel should be on or off
```

## REST
All important rest files are under `django_part/Wash template/rest_scripts`
All url to method mappings are in the file `urls_rest.py`
The necessary methods are splitted into views_USECASE.py
The methods are mostly in following structure:
```py
#import classes
def method(request):
  result_from_check = utilities.basic_request_check(request,[...])# list of keys(strings)
  if isinstance(result_from_check, HttpResponse):
    return result_from_check
  variable_1= result_from_check["key1"]
  variable_2= result_from_check["key2"]
  
  #Database access
  model_instance = utilities.search_object_by_attribute(Server class.MODEL,variable_1) #variable_1 is some kind of ID!
  if model_instance is  None:
    return utilities.server_message_response(message="no model found") 
  #more access stuff, the is None check is not necessary but better practice in the long run. 

  #model_instance.save()
  #model_instance.delete()
  json_ret = utilities.get_json_from_instance(current_game)
  return utilies.server_message_response(status=200, message= f"{json_ret}", identifier="DATA")

```

***

**Other useful utility functions**
In `django_part/WSSGTemplate/views.py`
Are generic get, set, get all functions!

```py
Def jsondict_to_obj(model_instance,json_dic):
 ...
```
Pass a model instance e.g Player, Lobby... and a dictionary of values which corresponds to the attributes of a model in models.py. 
It sets the corresponding values. And a little print if it's not possible


```py
def convert_ids_to_list_of_names(ids, server_class) -> list | None:
```
conversion of [1,2,3] to ["test1","test2","test3"]
Since I used a genericID as primary key.


```py
identifier, usage                   status code
MESSAGE - display in e.g. popup -   200
DATA    - use the data somehow  -   200
NOTHING - ignorable messages    -   200
ERROR   - error                 -   400
WARNING - warning               -   200
```
for server_message_response, mapping into the correct representation


```py
def get_json_from_instance(instance):
  ...
```
given a model, it returns a json with all variables inserted.


```py
def basic_request_check(request, keys=None, ignore_missing_values=False):
  ...
```
first check is if the request.method is a Post request.

Then it checks for keys to be extracted.
depending on ignore_missing_values it just warns the admin with a print or returns an error message.

it returns all extracted values as a dictionary

```py
def search_object_by_attribute(server_class, **kwargs):
  ...
```
basically a big try catch for the Model.objects.get(**kwargs) method. 

```py
def convert_specific_fields:
  ...
```
convert fields from python to C# syntax
e.g True to true or False to false or None to null





## Websocket

most methods which use the database can be converted with the decorater `@database_sync_to_async` 
see `def asearch_object_by_attribute(server_class,**kwargs):`

Mostly inherit from the `consumers_basic_layer.py -> BasicWSServerLayer` class
So following functions are provided:
 - adding to the channels from django
 - broadcasting and send functions
 - custom message to method mapping

for a broadcast (Sending a specific message to all connected clients) use:
`await self.send_broadcast_message(message=..., identifier="DATA", extra_message="X_data")`
if one only wants to send a response e.g message to the current connected client use:
`await self.send_messsage_to_client(message=..., identifier=..., status=...)`


## Use Postgres
The template is per default in SQLLITE3. To change it to postgres one needs to change multiple things.
The guide I used: https://medium.com/djangotube/django-sqlite-to-postgresql-database-migration-e3c1f76711e1
I didn't got the backup with "whole.json" and loading it to work! (just skip it I guess)

1. Download postgres for your PC [download link](https://www.postgresql.org/download/) I tested it with POSTGRESQL 16
2. install psycopg for python in pip [link to package](https://pypi.org/project/psycopg/). 
3. `pip install "psycopg[binary,pool]"`
4. In the template insert all necessary data into the settings.py at the `POSTGRES VALUES` e.g name, user, pw, port
5. **IMPORTANT** delete all migrations except of `__init__.py` in the `WSSGTemplate/migrations/` folder
6. run both commands `python manage.py makemigrations`and python manage.py migrate
7. open the django shell with `python manage.py shell`
   and insert following two lines: 
`from django.contrib.contenttypes.models import ContentType`
`ContentType.objects.all().delete()`

After these steps I got postgres running. Test it simply with a new super user and the admin panel. If it is not connected, you would not even connect