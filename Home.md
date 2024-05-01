Welcome to the WSSGTemplate wiki!

During the semester I will also update this wiki, if there are any missing information. Just contact me somehow ^^

This wiki serves as a guide for the WSSGTemplate provided in the Social Gaming Praktikum course at TUM for Informatics Games Engineering students.

For instructions on setup and installation, please refer to the [Installation Guide](Installation).

To understand the provided Unity code, navigate to the [Unity Content](<Unity Content>) section.

For explanations of the Django/Python code provided, visit the [Django Content](<Django Content>) section.

If you want the most important code snippets [Quick Reference](<Quick Reference>)

Just as a quick example for the Godot game engine [link](<Godot>)

Mapbox is already in the Project but the AR folders are REMOVED

Please contact me or open issue requests if some information is missing or any kind of bug!!

# Additional remarks:
During installation with an older unity version, it may be possible, that the code throws some errors about the lines ` await www.SendWebRequest();`. To resolve it, just delete the await of these lines.

Under File>build settings>player settings>other settings > configuration `Allow downloads over HTTP* to always allowed.
It should also work with https but I cannot guarantee it!