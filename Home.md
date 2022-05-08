Karel-AI uses several classes that you can see below in a diagram

Each class is intended for a specific thing and it will be described below:
* Botones(Drawable|Focusable) - Display UI controls to play, stop and reboot training process
* Mapa(Drawable|Focusable) - Display a map that is contained into each Karel class instance and contains all information of each map
* Icono(Drawable) - Display errors in screens, that will be err_pared, err_zumbador and err_fuera
* Karel(Drawable) - Display an entity of Karel (Blue arrow) that contains all logic to move into an instance of Mapa class and an instance of Codigo class
* Codigo - Contains all logic to execute each code of each instance of Karel
* Focusable - Interface that contains only an method to sense the keyboard and mouse usage
* Drawable - Superclass that contains all params and methods to display things in screen
* Main - Main class used to connect all classes

<img src="https://github.com/LuisFer666/karel-IA/blob/main/Clases.png" title="Clases.png" />
