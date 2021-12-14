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

## Crea un proyecto en Ionic

Crea un proyecto Ionic, esta app va a consumir el plugin que crearemos. 

![](https://fx2.com.uy/es/wp-content/uploads/2021/10/b1ed4171-19cb-4cf4-a809-3b81997fbe9d.jpg.webp)
![](https://fx2.com.uy/es/wp-content/uploads/2021/10/b1ed4171-19cb-4cf4-a809-3b81997fbe9d-1.jpg.webp)

Si no hay ningún error ejecutamos `ionic serve` y se debe abrir una pestaña del navegador con la App así y si quisiéramos desplegarlo: 

![](https://fx2.com.uy/es/wp-content/uploads/2021/10/4.jpg.webp)

Luego lo matamos para continuar **Ctrl + C**

## Instalar Capacitor

1) Instalar Ionic Native Core: `npm install @ionic-native/core`
2) Instalar plugin File:`npm install @ionic-native/file` .Con este plugin podremos determinar la ruta donde guardar los archivos, así como realizar otras operaciones como crear directorios, eliminar archivos, etc.
3) Actualizar plugins: `npx cap sync android` .Tras ejecutar este comando observarás cambios en archivos como `android/app/src/main/res/xml/config.xml`.

El resto de instalación de los plugins viene indicada en la parte de guía de instalación de plugins