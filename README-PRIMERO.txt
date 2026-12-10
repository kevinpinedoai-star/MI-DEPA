MI DEPARTAMENTO — PWA ANDROID (ALMACENAMIENTO LOCAL)
====================================================

Esta edición guarda la información en el almacenamiento local del navegador/celular.
No necesita cuenta, servidor, Supabase ni conexión para registrar y consultar tus datos una vez instalada.

ARCHIVOS
- index.html: aplicación.
- styles.css: diseño adaptable.
- app.js: funciones y almacenamiento local.
- manifest.webmanifest: configuración PWA.
- sw.js: caché para abrir la aplicación.
- icon-192.png / icon-512.png / icon.svg: iconos.

PUBLICACIÓN
1. Descomprime mi-departamento-pwa-local.zip.
2. Publica el contenido de esta carpeta en un hosting estático con HTTPS, por ejemplo:
   https://app.netlify.com/drop
3. Arrastra la carpeta del proyecto a Netlify Drop y espera la URL pública.
4. Abre la URL en Chrome Android.
5. Menú ⋮ > Instalar aplicación (o Agregar a pantalla principal).

USO Y RESPALDOS
- Los cambios se guardan automáticamente en este dispositivo.
- En Ajustes puedes exportar un respaldo JSON e importar ese mismo archivo después.
- También puedes exportar las compras a CSV.
- Guarda el JSON en Google Drive, correo o computadora periódicamente.
- Para cambiar de celular: exporta JSON en el antiguo, instala la PWA en el nuevo e importa el archivo desde Ajustes.

LIMITACIONES IMPORTANTES
- Los datos no se sincronizan entre celulares ni con la computadora.
- Los datos están vinculados al almacenamiento del navegador de este dispositivo. Borrar los datos del sitio/navegador puede eliminarlos.
- El modo sin conexión requiere que la app se haya abierto al menos una vez con internet para guardar su caché.
- No hay recuperación automática si pierdes el teléfono y no tienes un respaldo JSON.

PRIVACIDAD
Los datos de esta edición permanecen en el almacenamiento local del navegador y no se envían a una base de datos remota.
