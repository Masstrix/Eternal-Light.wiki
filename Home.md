<div align="center">
   <img src="https://i.imgur.com/9ghQYEC.png">
</div>

# About
Eternal Light is a simple plugin that ports the functions of a mod to be a plugin. Allowing players to see the light levels around them making it easy to find spawn-able areas quickly.


# Pages
* [[Mappings and how they work|Mappings]]
* [Submit a Bug Report or Issue](https://github.com/Masstrix/Eternal-Light/issues/new)
* [Spigot Page](https://www.spigotmc.org/resources/eternal-light.50961/)


# Configuration
```yml
update-notifications: true
radius: 5
default-mode: SPAWNABLE
```
The config has been kept simple to understand and lightweight.

* **Update Notifications** - if true will notify admins if there is an update available.<br>
* **Radius** - Sets how far away players can see the light level display. This has a hard limit of 20. Note that it is recommended to keep this low as it gets expoenetiionally more heavy on the server the larger this is.<br>
* **Default Mode**-  Sets the default mode for when players firs do /ll. Modes are _SPAWNABLE_, _ALL_ and _LIGHTLEVEL_.