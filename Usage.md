# UUIDMethods - Usage

To use UUIDMethods you have to add the jar from [Spigot](https://www.spigotmc.org/resources/api-uuidmethods.26618/) to your Buildpath. After adding the jar you can add the Methods from this wiki to your source.

**If you want to prevent Laags, you should load the Methods asynchronous!**

## Get Username

### getUsername()
Loads Data if Mojang-Servers online from Mojang-Servers. If the servers offline, the data will be loaded from the Database.
Returns if no Data could be found `null`.
Note: