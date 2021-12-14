Partimos de la base de que Ionic al crear un proyecto que no está en blanco, el mismo nos genera la estructura básica que incluiría en nuestro caso las carpetas de **Tab1**,**Tab2**,**Tab3**,**Tabs**. A partir de aquí como ahora veremos en la imagen a continuación veremos como he distribuido el resto de archivos intentando siempre realizarlo de la mejor manera posible.

![](https://cdn.discordapp.com/attachments/770749347750739999/920187855316320306/Untitled_Diagram.drawio_1.png)

Los archivos de la carpeta APP los he distribuido de la siguiente manera : 

- _**TABS,TAB1,TAB2,TAB3**_ ----> Sería la estructura generado por defecto aquí en donde se desarrolla gran parte del proyecto ya que es donde tenemos las notas 
                            y las tablas, los ion-searchbar, y algunos plugins.

- _**SHARED**_ ----> Sería la zona que yo he elegido para alojar los ficheros** note.interface.ts** es decir las interfaces de las clases que usaremos en 
 el          proyecto.

-_** SERVICES**_