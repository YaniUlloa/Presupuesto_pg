# Presupuesto 2027

Aplicación de presupuesto familiar para celular y computador. Cada persona entra con su correo y clave, y sus registros quedan en una base de datos en línea (Firebase).

## Qué hace

- Registra ingresos con monto y descripción. La fecha se pone sola al guardar.
- Descuenta en cadena, sobre lo que va quedando: diezmo 10%, ahorros 10%, gastos diarios 70% y deudas 20%. Cada descuento se puede desmarcar.
- Muestra el total disponible, el total de egresos y un reporte general, y descarga todo en Excel.
- Permite compartir un presupuesto con familiares, agregando su correo.
- Sin sesión iniciada, guarda solo en ese dispositivo.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa |
| `config.js` | Aquí se pegan los datos de tu proyecto de Firebase |
| `firestore.rules` | Reglas que protegen los datos. Se copian en Firebase |
| `base-datos.js` | Conexión con Firebase (Firebase JS SDK 13.5.1, licencia Apache 2.0) |
| `exceljs.min.js` | Genera los Excel (ExcelJS 4.4.0, licencia MIT) |
| `.gitignore` | Evita subir Excel y respaldos con datos personales |

## Puesta en marcha (una sola vez)

La hace solo quien administra la aplicación.

### 1. Crear el proyecto

1. Entra a [console.firebase.google.com](https://console.firebase.google.com/) y crea un proyecto, por ejemplo `presupuesto-familiar`. Google Analytics y Gemini son opcionales: puedes desactivarlos.
2. Mantén el plan **Spark**, que es gratuito. No necesitas el plan Blaze ni agregar una tarjeta.

### 2. Activar las cuentas

1. En el menú, abre **Authentication** y presiona **Comenzar**.
2. En **Método de acceso**, activa **Correo electrónico/contraseña** y guarda. Deja desactivada la opción de vínculo sin contraseña.

### 3. Crear la base de datos

1. Abre **Firestore** y presiona **Crear base de datos** (o **Agregar base de datos**).
2. Elige la edición **Standard**.
3. En el ID de la base de datos, deja **`(default)`**. Con otro nombre la aplicación no la encuentra.
4. Elige la ubicación. `southamerica-west1` es Santiago de Chile. Elígela bien, porque después no se cambia.
5. Elige **modo de producción** y crea la base.

### 4. Publicar las reglas (no te saltes este paso)

1. En Firestore, abre la pestaña **Reglas**.
2. Borra lo que aparece, pega **todo** el contenido de `firestore.rules` y presiona **Publicar**.

Sin estas reglas la aplicación no puede guardar. Nunca uses el modo de prueba con datos reales: deja la base abierta a cualquiera.

### 5. Conectar la aplicación

1. En la página principal del proyecto, presiona el ícono **Web** (`</>`), escribe un sobrenombre y presiona **Registrar app**. No actives Hosting.
2. Verás un bloque `firebaseConfig`. Copia cada valor en `config.js`, entre las comillas que corresponden.
3. Sube los archivos a GitHub y espera unos minutos a que se actualice la página.

Los nombres de los botones pueden variar un poco según el idioma.

## Comprobar la seguridad

Hazlo antes de cargar datos reales, con dos correos tuyos:

1. Crea la primera cuenta y guarda un sueldo de prueba.
2. En otro navegador o en modo incógnito, crea la segunda cuenta. **No debe ver** el sueldo de la primera.
3. Comparte desde la primera con el correo de la segunda. Confirma ese correo con el mensaje recibido y presiona **Ya lo confirmé**. Ahora sí debe aparecer.
4. Quita el correo. La segunda cuenta debe perder el acceso.

## Compartir con la familia

1. En **Compartir mi presupuesto**, agrega el correo de tu familiar.
2. Esa persona crea su cuenta con ese mismo correo y lo confirma.
3. Arriba verá una lista para elegir entre su presupuesto y el tuyo.

Quien recibe el acceso puede ver, editar y eliminar los registros.

## Privacidad

- Quien administra el proyecto de Firebase puede ver los registros de todos desde la consola. Cuéntaselo a quienes la usen, y protege tu cuenta de Google con verificación en dos pasos.
- Los datos de `config.js` no son secretos, aunque GitHub pueda avisarte que encontró una clave de API de Google. Lo que protege la información son las reglas del paso 4.
- Cuando tu familia ya tenga sus cuentas, puedes impedir que otros se registren: en **Authentication > Configuración > Acciones del usuario**, desactiva la creación de cuentas.
- En equipos compartidos, usa **Cerrar sesión** al terminar.
- El plan gratuito no incluye copias de seguridad automáticas. Usa **Descargar respaldo** cada cierto tiempo.

## Si algo falla

| Qué aparece | Qué hacer |
|---|---|
| "Falta conectar la base de datos" | `config.js` está vacío o GitHub aún no publica el cambio |
| "Los datos de config.js no son correctos" | Copia otra vez los valores del paso 5 |
| "Falta activar el acceso con correo" | Repite el paso 2 |
| "La base de datos rechazó el acceso" | Repite el paso 4 y pega las reglas completas |
| Se queda en "conectando…" | Revisa que la base exista y se llame `(default)` |
| No llega el correo de confirmación | Revisa spam y usa **Enviar el correo otra vez** |
