# Unity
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

# Port Forwarding
## Serveo
`ssh -R SUBDOMAIN_SERVEO:80:127.0.0.1:8000 serveo.net`
## ngork (slower than localhost and serveo!)
if using the .exe `ngrok http --domain=SUBDOMAIN_NGROK 8000`
otherwise the uncommented code in django_part/django_part_asgi.py  should work mostly 