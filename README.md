# Función:
    Proyecto web que realiza el registro y consulta de productos.

# Despliegue automático:
    Al hacer push a la rama main, GitHub Actions ejecuta las pruebas y, si
    pasan, publica la aplicación en InfinityFree mediante FTP.

    En la configuración del repositorio, agrega estos secretos:
    - FTP_SERVER: servidor FTP de InfinityFree
    - FTP_USERNAME: usuario FTP
    - FTP_PASSWORD: contraseña FTP

    El archivo config/conexion.php no se incluye en el repositorio. Configura
    ese archivo directamente en el servidor con los datos de la base de datos;
    el despliegue no elimina archivos existentes en el servidor.

# Tecnologías:
    CSS 
    XAMPP:
        PHP 8.2.12
        MariaDB
        Apache
    

# Instalaciones:
    - Se debe instalar XAMPP versión 3.3.0 o superior
    - Instalar un navegador

# Configuración:
    - Descargar el proyecto en XAMPP/htdocs/(nombre_proyecto)
    - Abrir la carpeta del proyecto en un editor de codigo
    - Se deben activar los servicios Apache y MySQL de XAMPP desde el panel
    - Abrir un Gestor de BD
    - Se requiere crear una base de datos para el proyecto
    - Pegar el script base_datos.sql (que se encuentra en este proyecto) en la nueva DB creada y ejectura
    - Verificar el archivo de conexion.php y que los datos sean correctos 
    - Consultar la página web en el navegador con la url "localhost/(nombre que se le asigno a la carpeta del proyecto)/"

