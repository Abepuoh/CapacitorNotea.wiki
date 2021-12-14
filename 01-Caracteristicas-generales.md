El propósito del siguiente post es brindarles una guía básica para crear un plugin de Capacitor para Ionic, en el cual, por el momento, solo contemplaré Android. 

De esta manera, espero que el siguiente post ayude a personas que quieran crear un proyecto en Ionic con un plugin de Capacitor.


| COMANDO:              | UTILIDAD  |
| ------------------ | --------- |
| `npm init @capacitor/plugin`            | Crea un plugin capacitor base |
|  `npm install`                  | Instala las dependencias del package.json  |
|  `npm run build`               | Genera el plugin importable  |
|  `ionic start  myApp`                  | Genera un proyecto App nuevo |
|  `ionic build`                  | Genera/actualiza la plataforma www |
|  `ionic cap add android`                  | Genera la plataforma android |
|  `ionic cap open android`                  | Abre el proyecto de android con Android Studio  |
|  `ionic cap run android`                  | Sincroniza el proyecto de ionic con la app Nativa |
|  `firebase init`                  | Conectas el proyecto con firebase  |
|  `firebase deploy`                  | Despliegas la aplicación en firebase |

## CREA UN PROYECTO EN IONIC

Crea un proyecto Ionic, esta app va a consumir el plugin que crearemos. 

![](https://fx2.com.uy/es/wp-content/uploads/2021/10/b1ed4171-19cb-4cf4-a809-3b81997fbe9d.jpg.webp)
![](https://fx2.com.uy/es/wp-content/uploads/2021/10/b1ed4171-19cb-4cf4-a809-3b81997fbe9d-1.jpg.webp)

Si no hay ningún error, se debe abrir una pestaña del navegador con la App así: 

![](https://fx2.com.uy/es/wp-content/uploads/2021/10/4.jpg.webp)

Luego lo matamos para continuar **Ctrl + C**