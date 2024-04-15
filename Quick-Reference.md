# Unity
## Template Settings
Under `wssgtemplate/wssg_unity/Assets/Scripts/Templates strings.cs `

```cs
public bool debug= //use localhost or use the static domain 
public string url= //given the server or ngrok or localhost url as string
```

## REST
**DefaultCallback**
```cs
public void DefaultCallback(ServerMessage serverMessage)
{
  if (serverMessage.IsShowMessage())
    Debug.Log(serverMessage.message);
}
```

***

**Send Data to Server (Dictionary)**
```cs
public async void DataToServer()
{
  //change dataToSend, URL (e.g "rest/signin")
  var dataToSend = new Dictionary<string, object>
  {
    { "id", 42 },
    { "username", "Max Mustermann" },
    { "course", "SGP" }
  };
  await ServerCaller.Instance.GenericSendAsync("URL", dataToSend, DefaultCallback);
}
```

**Send Data to Server (WWWForm)**
```cs
public async void DataToServer()
{
  //change dataToSend, URL (e.g "rest/signin")
  var dataToSend= new WWWForm();
  dataToSend.AddField("id", 42);
  dataToSend.AddField("username", "Max Mustermann");
  dataToSend.AddField("course", "SGP");
  await ServerCaller.Instance.GenericSendAsync("URL", dataToSend, DefaultCallback);
}
```

**Send Data to Server (IEnumerator)**
```cs
public IEnumerator void DataToServer()
{
  //change form, URL (e.g "rest/signin")
  var dataToSend= new WWWForm();
  dataToSend.AddField("id", 42);
  dataToSend.AddField("username", "Max Mustermann");
  dataToSend.AddField("course", "SGP");
  yield return ServerCaller.Instance.GenericSend("URL", dataToSend, DefaultCallback);
}
```

What kind of combination (Dictionary, async, IEnumerator or WWWForm) you use is completely free!

***

**Request Data to Server**
```cs
public async void DataFromServer()
{
  //change URL (e.g "rest/signout")
  await ServerCaller.Instance.GenericRequest("URL", DefaultCallback);
}
```

using the callbacks One can more easily Deserialize the response.

```cs
public void ExampleCallback(ServerMessage serverMessage)
{
  if(serverMessage.IsError())
  {
    Debug.Log("Error");
    return;
  }
  var serverData= JsonConvert.DeserializeObject<T>(serverMessage.message);
  #DO STUFF
```

I suggest using Newtonsoft.JsonConvert, which is already installed via the Plugins folder.
see following [discussion](https://forum.unity.com/threads/jsonutilities-tojson-with-list-string-not-working-as-expected.722783/).
In short JsonUtility cannot serialize List<T> which is used for example in a leaderboard.
so JsonUtility.FromJson<List<T>>(data) would mostly result in {} instead of the [{"key":value"},{"key":value"},{"key":value"}...]


## Websocket

Mostly inherit from the ˋCommunicationWS.cs -> CommunicationWS ˋ class
So following functions are provided:
 - Generating ServerMessages
 - SendMessage shortcuts
 - Connecting to the Websocket without url building (provided)
 - basic implementation of the event subscription methods.
Sending Message is mostly the same, see above.
instead of the ServerCaller.instance use the provided method SendMessageAsync(GenerateServerMessage(...))

ATTENTION:
One does not need to use any kind of Timer which periodically asks for the newest data, since it can simply be replaced by sending a broadcast. 
but any kind of UI update needs to be delayed till the next Update method -> cache the data!
The REST logic with the callbacks is more of a workaround in the public ovverride void WSOnOnMessage(...) method.
since every message passes through the OnMessageEvent. One theoretically need to divide them again.





# Python
```
python .\manage.py runserver      #run server 
python .\manage.py makemigrations #changes use this first 
python .\manage.py migrate        #then use this command
```
## Template Settings (Python)
Under `django_part/django_part/settings.py`
#subdomain and tokens are STRINGS
```py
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

# Port Forwarding
## Serveo
`ssh -R SUBDOMAIN_SERVEO:80:127.0.0.1:8000 serveo.net`
If the prompt after this command is not something like
`Forwarding HTTP traffic from https:// SUBDOMAIN_SERVEO.serveo.net`
Then follow the instructions.

## ngork (slower than localhost and serveo!)
First under ngrok.com create an account and go to the Domains tab on the left side and create the domain.
And copy the auth token into the `django_part/django_part/settings.py` file see [Template Settings (Python)](#template-settings-python) 

 
If using the .exe `ngrok http --domain=SUBDOMAIN_NGROK 8000`
otherwise the uncommented code in `django_part/django_part_asgi.py`  should work mostly.
If using only REST/Http Request, the provided code works with a static domain.
If using Websockets, ngrok free plan cannot provide an static TCP url. So the URL for this use case is only temporary. 
I would suggest having a prompt at the beginning to insert the TemplateSettings url.   e.g 1.tcp.eu.ngrok.io:12345 (see docs)[https://ngrok.com/docs/network-edge/domains-and-tcp-addresses/]
If u still wanna use ngrok with WS/TCP then change the following things:
use ngrok.exe: 
`ngrok tcp --domain=SUBDOMAIN_NGROK 8000`
Use provided code:
`django_part/django_part/asgi.py`
Change the line in the setup function
`listener = await ngrok.forward(addr=listen, domain=subdomain, authtoken=token, proto="tcp")` the change is proto="tcp"! 
           
