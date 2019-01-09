# Compiling
### ![Windows](https://i.imgur.com/t23p9tU.png) Windows
* [Download](https://github.com/KaidoRen/ShopAPI/archive/master.zip) actual plugin version.
* Copy the files from the include folder to the include folder next to your compiler.
* Copy the _shop_api.sma_ and _shop_stubplugin.sma_ files to the folder next to your compiler.
* Drag _shop_api.sma_ and _shop_stubplugin.sma_ files onto _compile.exe_.

### ![Linux](https://i.imgur.com/AzhAYR4.png) Linux
* [Download](https://github.com/KaidoRen/ShopAPI/archive/master.zip) actual plugin version.
* Copy the files from the include folder to the include folder next to your compiler.
* Copy the _shop_api.sma_ and _shop_stubplugin.sma_ files to the folder next to your compiler.
* Change to the scripting (folder with sma files and compiler) folder in your shell with:
`cd addons/amxmodx/scripting`
* Run the script compile.sh by either: `chmod +x compile.sh; sh compile.sh`

# Installing
* Compiled files _shop_api.amxx_ and _shop_stubplugin.amxx_ move to your server _addons/amxmodx/plugins_ folder.
* In the configuration file _addons/amxmodx/configs/plugins.ini_, add two lines:
```ini
shop_api.amxx
shop_stubplugin.amxx
```