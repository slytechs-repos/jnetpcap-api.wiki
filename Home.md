Welcome to the jnetpcap-pro wiki!

## About *Protocol Packs*
Due to the large number of network protocols available and modeled by Sly Techs network libraries, various groups of related protocols have been broken up in to different modules called *Protocol Packs*. The base module, the [**core-protocols**][core-protocols] provides both protocol related runtime support as well as the *Core Protocol Pack* consisting of numerous commonly found protocols in any network such as ARPs, STP, IGMPs, IP/TCP/UDP etc...

A small protocol pack API found in package `com.slytechs.protocol.pack`, has been added to [**core-protocols**][core-protocols] module for management of all protocol packs. This API allows detection and loading of other protocol packs at runtime during initializtion.

As an example here is how you can list the status of all available protocol packs:
```java
Pack.listAllDeclaredPacks().forEach(System.out::println);
```
Will show something like this:
```
Pack [name="core"           ( 0/0x000), loaded=71 definitions]
Pack [name="options"        ( 1/0x040), loaded=46 definitions]
Pack [name="media"          ( 2/0x080), <pack not loaded>]
Pack [name="web"            ( 3/0x0C0), <pack not loaded but detected>]
Pack [name="telco"          ( 4/0x100), <pack not loaded>]
Pack [name="lte"            ( 5/0x140), <pack not loaded>]
Pack [name="database"       ( 6/0x180), <pack not loaded>]
Pack [name="microsoft"      ( 7/0x1C0), <pack not loaded>]
Pack [name="authentication" ( 8/0x200), <pack not loaded>]
```
This output shows that the "core" pack is loaded with a bunch of protocol definitions and that the "web" pack is detected on VM's module path but wasn't loaded. Packs can be loaded with `Pack.loadAllDetectedPacks()`. If executed, the previously generated output will immediately be different:
```
Pack [name="core"           ( 0/0x000), loaded=71 definitions]
Pack [name="options"        ( 1/0x040), loaded=46 definitions]
Pack [name="media"          ( 2/0x080), <pack not loaded>]
Pack [name="web"            ( 3/0x0C0), loaded= 3 definitions]
Pack [name="telco"          ( 4/0x100), <pack not loaded>]
...
```
> **Note:** "web" pack is currently under development and only 3 protocol definitions were released at this time, but a lot more are coming.

[core-protocols]: <https://github.com/slytechs-repos/core-protocols>
