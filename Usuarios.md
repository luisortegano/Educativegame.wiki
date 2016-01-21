### Directorio de almacenamiento de imágenes referentes a usuarios
Application.persistentDataPath + Path.AltDirectorySeparatorChar + users + profile + [id-user].png
Ejemplo: Application.persistentDataPath/users/profile/[id-user].png

La clase UserSQLite.cs es la encargada de mantener la definición de la dirección del folder

`
public class UserSQLite {
    public static string PROFILE_IMAGE_PATH = ...;
}
`