Antes de empezar en esta sección comentar que esta ha sido la parte del proyecto que más me ha gustado ya que he podido investigar mucho y conocer más el funcionamiento de los plugins en Ionic, además que el poder conseguir que funcione es una experiencia muy satisfactoria. 
Gustos a parte, también he comentar que no todo es perfecto ya que aunque la instalación es igual las funcionalidades que hay entre Capacitor y Cordova son   abismales, uno (Cordova) esta muy consolidado y tiene muchos tutoriales, el otro esta prácticamente vacío en comparación aunque haya también muchos plugins estos carecen de información y documentación, lo que hace que sea muy poco accesible.

### Speech-Recognition 

## Instalación

To use npm

```bash
npm install @capacitor-community/speech-recognition
```

```bash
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
