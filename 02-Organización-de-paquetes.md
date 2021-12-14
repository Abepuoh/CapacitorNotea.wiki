Partimos de la base de que Ionic al crear un proyecto que no está en blanco, el mismo nos genera la estructura básica que incluiría en nuestro caso las carpetas de **Tab1**,**Tab2**,**Tab3**,**Tabs**. A partir de aquí como ahora veremos en la imagen a continuación veremos como he distribuido el resto de archivos intentando siempre realizarlo de la mejor manera posible.

![](https://cdn.discordapp.com/attachments/770749347750739999/920187855316320306/Untitled_Diagram.drawio_1.png)

Los archivos de la carpeta APP los he distribuido de la siguiente manera : 

- _**TABS,TAB1,TAB2,TAB3**_ ----> Sería la estructura generado por defecto aquí en donde se desarrolla gran parte del proyecto ya que es donde tenemos las notas 
                            y las tablas, los ion-searchbar, y algunos plugins.

- _**SHARED**_ ----> Sería la zona que yo he elegido para alojar los ficheros ** note.interface.ts** es decir las interfaces de las clases que usaremos en 
 el          proyecto.

- _** SERVICES**_ ----> Esta carpeta corresponde con todos los servicios que tengo en esta aplicación y donde podríamos ubicar Notas.Service, Auth.Service o Guard.Service indispensable para el funcionamiento o la protección de rutas. 

- _** PAGES**_ ----> Esta carpeta fue creada después de comenzar el proyecto y decidí que todas las "páginas" que tuvieran relevancia deberían ir dentro, el problema era que al pasar TABS, TAB1, TAB2 y TAB3 no cogía bien las rutas y por eso decidí dejar esas fuera y el resto dentro de la carpeta PAGES.
Aquí dentro encontraríamos EditModal, Login, Register y Recovery.

- _** EXPLORE**_ ----> Barra de exploración que solo lleva: 
``` html
<div id="container">
  <strong>{{ name }}</strong>
  <p>Explore <a target="_blank" rel="noopener noreferrer" href="https://ionicframework.com/docs/components">UI Components</a></p>
</div>
```
No tiene muchas mas relevancia.