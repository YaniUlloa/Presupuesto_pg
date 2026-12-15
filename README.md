# Presupuesto 2027

Aplicación de presupuesto familiar para celular y computador. Cada persona entra con su cuenta de Google y sus registros se guardan en **su propio Google Drive**. No depende de Claude ni de ningún servidor propio.

## Qué hace

- Registra ingresos con monto y descripción. La fecha se pone sola al guardar.
- Descuenta en cadena, sobre lo que va quedando: diezmo 10%, ahorros 10%, gastos diarios 70% y deudas 20%. Cada descuento se puede desmarcar.
- Muestra el total disponible, el total de egresos y un reporte general.
- Descarga los registros en Excel.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa |
| `config.js` | Aquí se pega el ID de cliente de Google |
| `exceljs.min.js` | Genera los Excel (ExcelJS 4.4.0, licencia MIT) |
| `.gitignore` | Evita subir Excel y respaldos con datos personales |

## Puesta en marcha (una sola vez)

La hace solo quien administra la aplicación. Los demás solo abren la página y presionan **Conectar Google Drive**.

### 1. Publicar en GitHub Pages

1. Crea un repositorio en GitHub, por ejemplo `presupuesto-familiar`. Con el plan gratuito debe ser **público**.
2. Sube los archivos de esta carpeta (**Add file > Upload files**), sin la carpeta que los contiene.
3. Entra a **Settings > Pages**. En **Source** elige **Deploy from a branch**, luego `main` y `/ (root)`, y guarda.
4. En unos minutos tendrás la dirección: `https://TU-USUARIO.github.io/presupuesto-familiar/`

### 2. Crear el acceso a Google Drive

En la [consola de Google Cloud](https://console.cloud.google.com/):

1. Crea un proyecto, por ejemplo `Presupuesto familiar`.
2. Busca **Google Drive API** y presiona **Habilitar**.
3. Entra a **Google Auth Platform > Branding** y presiona **Comenzar**. Escribe el nombre de la aplicación y tu correo, y en **Público** elige **Externo**.
4. En **Acceso a los datos**, agrega el permiso `https://www.googleapis.com/auth/drive.file`.
5. En **Público**, agrega como usuarios de prueba los correos de tu familia, incluido el tuyo.
6. En **Clientes**, presiona **Crear cliente** y elige **Aplicación web**.
7. En **Orígenes autorizados de JavaScript**, agrega `https://TU-USUARIO.github.io`, sin el nombre del repositorio y sin `/` al final. Deja vacíos los URI de redireccionamiento.
8. Copia el **ID de cliente**, que termina en `.apps.googleusercontent.com`.

### 3. Unir las dos partes

1. En GitHub abre `config.js`, presiona el lápiz y pega el ID entre las comillas.
2. Guarda con **Commit changes** y espera un par de minutos.
3. Abre tu dirección y presiona **Conectar Google Drive**.

Los nombres de los botones de Google y GitHub pueden variar un poco según el idioma.

### Más adelante: abrirla a otras personas

En modo de prueba solo entran los correos de la lista (hasta 100). Para que entre cualquier cuenta de Google, usa **Publicar aplicación** en **Público**.

## Dónde quedan los datos

- En el Drive de cada persona, en un archivo llamado `Presupuesto 2027 - datos.json`. No lo edites a mano.
- La aplicación solo puede ver los archivos que ella misma creó, no el resto del Drive.
- En cada dispositivo queda una copia para trabajar sin conexión. **Salir** la borra. En un equipo compartido, sal siempre al terminar.
- Cada cuenta tiene sus propios registros. Para que dos personas vean los mismos, deben entrar con la misma cuenta.

## Si algo falla

| Qué aparece | Qué hacer |
|---|---|
| "Falta configurar Google" | `config.js` está vacío o GitHub aún no publica el cambio |
| Google dice `origin_mismatch` | El origen del paso 2.7 no coincide exactamente con tu dirección |
| Google dice `access_denied` | Agrega ese correo como usuario de prueba (paso 2.5) |
| "Falta activar la Google Drive API" | Repite el paso 2.2 |
| "El navegador bloqueó la ventana" | Permite las ventanas emergentes para la página |

La sesión con Google dura cerca de una hora. Al guardar después de ese tiempo, puede abrirse un momento la ventana de Google.

## Probar en tu computador

Con Python instalado, ejecuta `python -m http.server 8000` en esta carpeta y abre `http://localhost:8000`. Para conectar Google desde ahí, agrega `http://localhost:8000` y `http://localhost` a los orígenes del paso 2.7.
