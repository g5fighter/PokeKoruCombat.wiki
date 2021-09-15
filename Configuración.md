# ¿Qué necesito para que todo funcione correctamente?
Dado que realizo la programación de mi código en directo por seguridad he tenido que introducir los tokens mediante variables de entorno, de esta manera mis códigos quedaban seguros.

## ¿Y esto en que me afecta?
Si estás usando este programa en Windows sólo tendrás que crear en la raíz del proyecto un archivo llamado **.env**
En este archivo tendrás que añadir lo siguiente:  
```
OAUTH_TOKEN="TuToken"  
CHANNEL="CanalAlQueSeConecta"
```  
El token que tienes que introducir lo obtienes haciendo uso de esta web: [Generador Oauth](https://twitchapps.com/tmi/)
En Linux, creo que con solo crear y asignar la variable de entrono bastaría.