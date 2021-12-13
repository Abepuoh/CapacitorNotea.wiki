Antes de empezar en esta sección comentar que esta ha sido la parte del proyecto que más me ha gustado ya que he podido investigar mucho y conocer más el funcionamiento de los plugins en Ionic, además que el poder conseguir que funcione es una experiencia muy satisfactoria. 
Gustos a parte, también he comentar que no todo es perfecto ya que aunque la instalación es igual las funcionalidades que hay entre Capacitor y Cordova son   abismales, uno (Cordova) esta muy consolidado y tiene muchos tutoriales, el otro esta prácticamente vacío en comparación aunque haya también muchos plugins estos carecen de información y documentación, lo que hace que sea muy poco accesible.

## Speech-Recognition 

Os dejaré un enlace a la documentación que realicé.
![]( https://drive.google.com/file/d/1YqrtqRcTcG86EZRMdPrNGSApcjuZQ0D1/view?usp=sharing)

To use npm

```bash
npm install @capacitor-community/speech-recognition
npx cap sync
```
Para Android : Registra la aplicación en el mainActivity();

```java
import com.getcapacitor.community.speechrecognition.SpeechRecognition;

public class MainActivity extends BridgeActivity {
  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    //AQUI LOS PUGLIN NO OFICIALES
    registerPlugin(GoogleAuth.class);
    registerPlugin(SpeechRecognition.class);
  }
}
```
## Método Disponibles

| Nombre                  | Android | iOS | Web |
| :-------------------- | :------ | :-- | :-- |
| available             | ✅      | ✅  | ❌  |
| start                 | ✅      | ✅  | ❌  |
| stop                  | ✅      | ✅  | ❌  |
| getSupportedLanguages | ✅      | ✅  | ❌  |
| hasPermission         | ✅      | ✅  | ❌  |
| requestPermission     | ✅      | ✅  | ❌  |

## Usabilidad

```typescript

import { SpeechRecognition } from "@capacitor-community/speech-recognition";

/**
 * Este método comprobará si la función de reconocimiento de voz está disponible en el dispositivo.
 * @param ninguno
 * @returns disponible- boolean true/false 
 */
SpeechRecognition.available();
/**
 * Este método empezará a escuchar las expresiones.
 * @param language - clave del idioma devuelta por getSupportedLanguages()
 *        maxResults - número máximo de resultados a devolver (5 es el máximo)
 *        prompt - mensaje que se mostrará en la ventana emergente (sólo en Android)
 *        partialResults - devuelve resultados parciales si se encuentran
 * @returns void
 */
SpeechRecognition.start({
  language: "es-ES",
  maxResults: 2,
  prompt: "Say something",
  partialResults: true,
});
/**
 * Este método dejará de escuchar las expresiones.
 * @param ninguno
 * @returns void
 */
SpeechRecognition.stop();
/**
 * Este método devolverá la lista de idiomas soportados por el reconocedor de voz.
 * @param ninguno
 * @returns idiomas - array de idiomas
 */
SpeechRecognition.getSupportedLanguages();
/**
 * Este método checkeara si disponemos de permisos de audio.
 * @param ninguno
 * @returns permisos- boolean true/false 
 */
SpeechRecognition.hasPermission();
/**
 * Este método solicitará al usuario el permiso de audio.
 * @param ninguno
 * @returns void
 */
SpeechRecognition.requestPermission();
```

##Text-To-Speech 