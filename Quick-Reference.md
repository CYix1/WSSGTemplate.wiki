# Unity
## Template Settings
Under `wssgtemplate/wssg_unity/Assets/Scripts/Templates strings.cs `

```cs
public bool debug= //use localhost or use the static domain 
public string url= //given the server or ngrok or localhost url as string
#TODO mapbox?
```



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
  //change form, URL (e.g "rest/signin")
  var form = new WWWForm();
  form.AddField("id", 42);
  form.AddField("username", "Max Mustermann");
  form.AddField("course", "SGP");
  await ServerCaller.Instance.GenericSendAsync("URL", form , DefaultCallback);
}
```

**Send Data to Server (IEnumerator)**
```cs
public IEnumerator void DataToServer()
{
  //change form, URL (e.g "rest/signin")
  var form = new WWWForm();
  form.AddField("id", 42);
  form.AddField("username", "Max Mustermann");
  form.AddField("course", "SGP");
  yield return ServerCaller.Instance.GenericSend("URL", form, DefaultCallback);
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

# Python
```
python .\manage.py runserver      #run server 
python .\manage.py makemigrations #changes use this first 
python .\manage.py migrate        #then use this command
```
#Template Settings (Python)
Under `django_part/django_part/settings.py`
#subdomain and tokens are STRINGS
```py
subdomain_ngrok = #COPY THE STATIC URL FROM NGROK
token_ngrok = #COPY AUTHTOKEN FROM NGROK 
subdomain_serveo = #COPY THE STATIC USED IN THE SERVEO COMMAND
network_print = # True/False if one wants to analyse a little bit of the traffic!
use_ngrok = #True/False If automatic tunnel should be on or off
```

# Port Forwarding
## Serveo
`ssh -R SUBDOMAIN_SERVEO:80:127.0.0.1:8000 serveo.net`
If the prompt after this command is not something like
`Forwarding HTTP traffic from https:// SUBDOMAIN_SERVEO.serveo.net`
Then follow the instructions.

## ngork (slower than localhost and serveo!)
First under ngrok.com create an account and go to the Domains tab on the left side and create the domain.
And copy the auth token into the `django_part/django_part/settings.py` file see [Template Settings (Python)](<Template Settings (Python)>) 

 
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
           
