Clone the repo or get the files via zip.
# [Unity](https://unity.com/de)
download unity https://unity.com/de/download and install unityhub install a version e.g LTS
The Template was written in the version [2023.1.1f1](https://unity.com/releases/editor/whats-new/2023.1.1) but any newer version should be fine!

This template addionally uses the packages 

- [websocket c#](https://github.com/sta/websocket-sharp)

- [Newtonsoft Json](https://www.newtonsoft.com/json)
which are already in the Plugins Folder (so it is installed alread

### **use repo**
download repo and open the project in wssgtemplate/wssg_unity
the resolution of the template is a portrait one e.g 9:16
and check which url is used under TemplateSettings.cs
either the static domains by serveo/ngrok or localhost


### **new project**
create a new project
double click on the provided .unitypackage file
It should install all files.


# [Python](https://www.python.org/downloads/)
Download a python version > 3.10 
If you choose to use an older version a code change is needed and potential dependency problems can occur.
The code change would be in `search_object_by_attribute` method. since match case is a python 3.10 feature. Just swap it if the if elif block from the comments.

the packages for these templates are the following (requirements.txt):

```py
ngrok~=1.2.0 ;
channels~=4.0.0 ;
Django~=5.0.3 ;
asgiref~=3.8.0 ;
websockets~=12.0 ;
daphne~=4.1.0
```

in pycharm there will be a prompt to create an virtual environment. click yes.
the prompt with sql database you can decline!
following commands could be usefull:

```py
pip freeze #shows all installed packages
pip install package_name 
#start virtual environment 
#In cmd.exe
venv\Scripts\activate.bat
#In PowerShell <- mostly this
venv\Scripts\Activate.ps1
```

The terminal in pycharm mostly opens Powershell (on windows).


start the virtual environment in the terminal and check if all packages are installed otherwise try to install them.
At this point you can start the server by running
`python .\manage.py runserver`


# [Port Forwarding](https://en.wikipedia.org/wiki/Port_forwarding)
The easiest version I could find to enable some static domain.
Other deployments or similar would be the
- [beta version of ASGI for pythonanywhere](https://help.pythonanywhere.com/pages/AsgiDjango/)
- [Render.com](https://render.com/)
## [serveo](http://serveo.net/)
no real installation needed
only run following command ˋssh -R SUBDOMAIN:80:127.0.0.1:8000 serveo.netˋ and eventually follow the instructions shown.
## [Ngrok](https://ngrok.com/)
1. go to the website
2. make an account
3. go to the left sidebar-> Domains
4. create an Domain

### **use ngrok.exe**
1. download ngork.exe from the download tab. (Setup and Installation on the left sidebar)
2. and follow the instructions.
3. the command needs to use the port 8000 not 80!

### **use provided code**
1. go to settings.py
2. add the respective sensitive data (see left sidebar, setup& installation and Your Authtoken) to the beginning of settings.py
3. just run the server and after so me seconds there should be 2 links in the terminal one is the localhost and the other should be the url provided by ngrok (best case static domain!)

# Disclaimer
During development Serveo was down quite often, which is also the reason for providing a short guide for ngrok.
There shouldn't be any problems with the port forwarding on serveo, but if using Websockets and ngrok. One only has temporary urls no static urls!

