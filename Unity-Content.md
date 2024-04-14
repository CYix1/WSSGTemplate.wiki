# Unity
## File Structure
```cs
Assets
 - Mapbox    //stuff from the mapbox SDK
 - Plugins   //newtonsoft and websocketsharp are "installed"
 - Prefabs   //some prefabs like UI, servercaller etc.
 - Resources //special folder [see](https://docs.unity3d.com/Manual/SpecialFolders.html)
 - Scenes    //Scenes 
 - Scripts   //Scripts 
```

**Scenes**
```cs
Examples
 - Rest
   // use Combined.unity
    
 - WS
   - ChatWS        // Example Implementation for a chat with Websockets       
   - LeaderboardWS // Example Implementation for a leaderboard with Websockets
   - TTTWS         // Example Implementation for a Tic-Tac-Toe game with Websockets
 - TemplateScene.unity 
```

**Scripts**
```cs
- REST //relevant scripts which use REST
  //not all files but these systems are available
  - Authentication
  - Friendship
  - GetSet
  - Leaderboard
  - TTTGame
- ServerClasses 
  - ServerCaller.cs //Singleton for all REST based calls
  - ServerClass     //these classes corresponds to the models.py class
- Tools // some tools which can be used 
- WS //relevant scripts which use Websockets
  - CommunicationWS //Parent class which provide some functionality
  //not all files but these systems are available
  - Chat
  - Leaderboard
  - Tic-Tac-Toe Game
```


## Template Settings
Under `wssgtemplate/wssg_unity/Assets/Scripts/Templates strings.cs `


```cs
public bool debug= //use localhost or use the static domain 
public string url= //given the server or ngrok or localhost url as string
#TODO mapbox?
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





