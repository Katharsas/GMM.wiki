Welcome to the GMM wiki!  
<br/>
I belong to the team of the **Gothic Reloaded Mod** (see [Read Me](https://github.com/Katharsas/GMM) for more information). Our goal is overhauling the graphics of the ageing computer game "Gothic" from the german developer studio "Piranha Bytes".  
<br/>
Therefore we need to be able to manage all our tasks and a lot of game assets (textures, meshes, animations...). So I decided to start developing a software that will hopefully help us with all that. The GMM will provide basic task management functionality. Additionally, special asset task types will provide some asset management functionality. At the moment there are two asset task types, "Texture Task" and "3D Mesh/Model Task".  
<br/>
If you are interested in the details and the design of the GMM, you are at the right place. Keep in mind, this is pretty much a solo-project, so i don't spend too much time filling the Wiki and everything is work-in-progress. Some things are already outdated, most are incomplete too...  
<br/>
There is a page with a big list called [**Functional Requirements & Specifications**](https://github.com/Katharsas/GMM/wiki/Functional-Requirements-&-Specifications) of the GMM. It might be a good start to understand the kind and goal of the software.  
<br/>
If you want to build and try out the project, there is the [**Developers Environment Setup Guide**](https://github.com/Katharsas/GMM/wiki/Developers-Environment-Setup-Guide), which will get you started in no time.  
<br/>
<br/>
Also have a look at:  
* [Asset Management Specification](https://github.com/Katharsas/GMM/wiki/Asset-Management)
* [UI Mockups](https://github.com/Katharsas/GMM/wiki/UI-Mockups)
* [User Interface Ideas](https://github.com/Katharsas/GMM/wiki/User-Interface-Ideas)
<br/>
  
The software is developed using
* Spring MVC (Controller, View),
* Spring Security (Authentication),
* JSP (View),
* Java 1.7 (Domain Model, Service, Controller),
* XStream (Object to XML serializer as "Database")
* Reality Interactive's ImageIO TGA library ([GitHub](https://github.com/tmyroadctfig/com.realityinteractive.imageio.tga)) (Targa loading)
* ImgScalr (Image scaling)
* JQuery, jqueryFileTree plugin
* Greensock (js animation)
<br/>  
