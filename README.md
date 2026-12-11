# Práctica: WordPress en EC2 (AWS Academy) y web de una empresa local



## Datos generales

Cada alumno o alumna instala su propio WordPress sobre una pila LAMP en una instancia EC2 con Amazon Linux 2023, dentro del Learner Lab de AWS Academy. Después lo usa para construir el sitio web de una empresa de la localidad.

| Fase | Contenido | Sesiones orientativas (55 min) |
| --- | --- | --- |
| Partes 1–4 | Instancia EC2, pila LAMP, base de datos e instalación de WordPress | 3 |
| Parte 5 | Sitio web de la empresa local | 5–6 |
| Entrega | Memoria técnica y revisión del sitio | 1 |

**Objetivos de aprendizaje**

- Desplegar y asegurar un servidor virtual en la nube (red, puertos, claves SSH).
- Instalar y configurar un servidor web Apache con PHP y un SGBD MariaDB.
- Instalar, configurar y administrar un gestor de contenidos: temas, plugins, usuarios y roles.
- Diseñar y publicar un sitio web corporativo con contenidos estructurados.

**Requisitos previos:** acceso al curso Learner Lab, nociones de terminal Linux (cd, ls, nano, sudo) y de conexión por SSH.

**Entregables:** URL del sitio en funcionamiento, usuario de revisión para la profesora, memoria técnica con capturas en cada punto de control, exportación del contenido y copia de la base de datos.

## Parte 1. Lanzar la instancia EC2 en el Learner Lab

Al terminar esta parte tendrás una máquina Amazon Linux 2023 accesible por SSH (puerto 22) y por web (puerto 80), con una IP pública fija.

1. Entra en AWS Academy → tu curso → **Módulos** → **Learner Lab**. Pulsa **Start Lab** y espera a que el círculo junto a «AWS» se ponga verde. Pulsa **AWS** para abrir la consola.
2. Comprueba arriba a la derecha que la región es **N. Virginia (us-east-1)**. El Learner Lab solo permite us-east-1 y us-west-2 ([fuente](https://cyberlab.pacific.edu/courses/comp175/resources/aws-academy/AWS_Academy_Learner_Lab-Foundational_Services.pdf)).
3. Ve a **EC2 → Instancias → Lanzar instancias** y rellena:
   - **Nombre:** `wp-apellido` (por ejemplo, `wp-garcia`).
   - **AMI:** Amazon Linux 2023 (la que aparece por defecto).
   - **Tipo de instancia:** `t2.micro` o `t3.micro`. Si el panel de WordPress va lento, `t3.small`.
   - **Par de claves:** `vockey`.
   - **Configuración de red → Crear grupo de seguridad** llamado `wp-sg` con estas reglas de entrada: SSH (22) desde cualquier lugar o desde «Mi IP», y HTTP (80) desde cualquier lugar (0.0.0.0/0).
   - **Almacenamiento:** 10 GB gp3.
4. Pulsa **Lanzar instancia** y espera a que el estado sea «En ejecución» y las comprobaciones «2/2».
5. Asigna una **IP elástica**: EC2 → Red y seguridad → **Direcciones IP elásticas** → **Asignar** → selecciona la nueva IP → **Acciones → Asociar** → elige tu instancia. Es imprescindible: cada vez que se detiene el laboratorio la IP pública normal cambia, y WordPress guarda su URL en la base de datos.
6. Descarga la clave: en la página del Learner Lab, **AWS Details → Download PEM** (Linux/macOS/Windows con OpenSSH) o **Download PPK** (PuTTY). Se descarga como `labsuser.pem` o `labsuser.ppk`.

**Punto de control 1:** captura de la instancia en ejecución, del grupo de seguridad con sus reglas y de la IP elástica asociada.

## Parte 2. Conexión SSH e instalación de la pila LAMP

En esta parte se instalan Apache, PHP y MariaDB con los paquetes que indica la [guía oficial de AWS para AL2023](https://docs.aws.amazon.com/linux/al2023/ug/hosting-wordpress-aml-2023.html). Sustituye `IP_ELASTICA` por tu IP.

**Conexión.** Desde la carpeta donde está la clave:

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@IP_ELASTICA
```

Alternativa sin clave: EC2 → selecciona la instancia → **Conectar → EC2 Instance Connect**. Solo funciona si la regla SSH admite «cualquier lugar».

**Instalación.**

```bash
sudo dnf update -y
sudo dnf install -y httpd wget php php-fpm php-mysqlnd php-mysqli php-json php-devel \
  php-gd php-mbstring php-xml mariadb105-server
sudo systemctl enable --now httpd mariadb
```

**Prueba de PHP.** Crea una página de información y ábrela en el navegador en `http://IP_ELASTICA/phpinfo.php` (escribe `http://`, no `https://`):

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/phpinfo.php
```

Cuando la veas, bórrala: expone información del servidor.

```bash
sudo rm /var/www/html/phpinfo.php
```

**Asegurar MariaDB.** Ejecuta el asistente y responde: contraseña de root actual vacía (Intro), poner contraseña de root **sí**, eliminar usuarios anónimos **sí**, prohibir root remoto **sí**, eliminar base de datos de prueba **sí**, recargar privilegios **sí**.

```bash
sudo mysql_secure_installation
```

**Punto de control 2:** captura de `php -v`, de `systemctl status httpd mariadb` y de la página phpinfo en el navegador.

## Parte 3. Base de datos y usuario para WordPress

WordPress no debe usar la cuenta root de MariaDB: se crea una base de datos y un usuario propio con permisos solo sobre ella. Entra en MariaDB con la contraseña de root que acabas de poner:

```bash
sudo mysql -u root -p
```

Dentro de la consola de MariaDB (cambia la contraseña por una tuya y anótala para la parte 4):

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Cambia_Esta_Clave_2026';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;
EXIT;
```

**Punto de control 3:** captura de la salida de `SHOW DATABASES;` y de `SHOW GRANTS FOR 'wpuser'@'localhost';`. En la memoria, explica por qué no se usa root.

## Parte 4. Descarga, configuración e instalación de WordPress

Al final de esta parte, `http://IP_ELASTICA` muestra el sitio WordPress y puedes entrar al panel en `http://IP_ELASTICA/wp-admin`.

**1. Descargar y copiar los ficheros.**

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/
```

**2. Crear `wp-config.php`.**

```bash
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Cambia estas tres líneas con los datos de la parte 3 (`DB_HOST` se queda en `localhost`):

```php
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'Cambia_Esta_Clave_2026' );
```

En el mismo fichero, sustituye el bloque de claves `AUTH_KEY`… `NONCE_SALT` por el que genera [api.wordpress.org/secret-key/1.1/salt](https://api.wordpress.org/secret-key/1.1/salt/). Guarda con Ctrl+O y sal con Ctrl+X.

**3. Activar los enlaces permanentes** (permite que Apache lea el `.htaccess` de WordPress):

```bash
sudo sed -i '/<Directory "\/var\/www\/html">/,/<\/Directory>/ s/AllowOverride None/AllowOverride All/' /etc/httpd/conf/httpd.conf
```

**4. Permisos.** Apache (usuario `apache`) debe ser propietario para que WordPress pueda instalar temas, plugins y subir imágenes:

```bash
sudo chown -R apache:apache /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
sudo systemctl restart httpd php-fpm
```

**5. Instalador web.** Abre `http://IP_ELASTICA` y completa:

- Idioma: Español.
- Título del sitio: nombre de la empresa.
- Usuario administrador: distinto de `admin`, con contraseña robusta.
- Correo: el tuyo del centro.
- Visibilidad: marca **Disuadir a los motores de búsqueda de indexar este sitio**.

**6. Ajustes iniciales** en el panel:

- Ajustes → Generales: zona horaria **Madrid**, formato de fecha español.
- Ajustes → Enlaces permanentes: **Nombre de la entrada**.
- Borra la entrada «¡Hola, mundo!», la página de ejemplo y los plugins que no uses.

**Punto de control 4:** captura del sitio en el navegador con la IP visible, del panel de administración y de Ajustes → Enlaces permanentes.

## Parte 5. Sitio web de una empresa local

Con WordPress ya instalado, cada alumno o alumna crea el sitio corporativo de un negocio de la localidad: comercio, taller, panadería, academia, clínica veterinaria, casa rural…

**Elección de la empresa.** Antes de empezar, entrega a la profesora una ficha breve: nombre del negocio, sector, público objetivo, 3 servicios o productos principales y paleta de colores propuesta. Si es una empresa real, el sitio debe dejar claro que es un ejercicio de clase: añade en el pie el texto «Sitio de prácticas del ciclo SMR, no oficial» y mantén activada la opción de disuadir a los buscadores. No publiques datos personales de nadie.

**Requisitos mínimos**

- [ ] Tema de bloques (por ejemplo, Twenty Twenty-Five) personalizado desde Apariencia → Editor: logotipo, colores, tipografía, cabecera y pie con datos de contacto y horario.
- [ ] Páginas: Inicio, Quiénes somos, Servicios o Productos, Contacto, Aviso legal y Política de privacidad.
- [ ] Menú de navegación con todas las páginas y página de inicio estática (Ajustes → Lectura).
- [ ] Sección de noticias o blog con al menos 3 entradas, 2 categorías, etiquetas e imagen destacada.
- [ ] Formulario de contacto con un plugin (Contact Form 7 o WPForms Lite).
- [ ] Mapa de ubicación incrustado (OpenStreetMap o Google Maps) en la página de contacto.
- [ ] Al menos 2 plugins instalados y justificados en la memoria.
- [ ] Usuarios: uno con rol **Editor** para la profesora y uno con rol **Autor** que haya publicado una entrada.
- [ ] Imágenes propias o con licencia libre (Pexels, Unsplash, Pixabay), con su origen citado y un peso inferior a 300 KB.
- [ ] Diseño comprobado en móvil (vista adaptable del navegador o un teléfono real).
- [ ] Copia de seguridad: Herramientas → Exportar (fichero XML) y volcado de la base de datos con `mysqldump`.

```bash
mysqldump -u wpuser -p wordpress > ~/copia_wordpress.sql
```

**Ampliaciones opcionales:** catálogo con WooCommerce (sin pasarela de pago real), sitio en dos idiomas o una página de preguntas frecuentes con bloques desplegables.

Nota: el formulario de contacto se mostrará y validará los campos, pero es probable que los correos no lleguen. AWS limita el envío por el puerto 25 desde EC2 y no hay un servidor SMTP configurado. Basta con demostrar que el formulario funciona.

## Entrega y rúbrica de evaluación

Se entrega en la plataforma del centro un único PDF con la memoria técnica, más el fichero XML exportado y el volcado `.sql`. La memoria incluye la URL del sitio y el usuario y la contraseña del rol Editor para la profesora. El sitio debe estar accesible en la fecha de revisión (laboratorio iniciado).

| Criterio | Peso | Qué se valora |
| --- | --- | --- |
| Instancia y red | 10 % | Tipo de instancia correcto, grupo de seguridad solo con los puertos necesarios, IP elástica asociada |
| Pila LAMP y base de datos | 15 % | Servicios activos y habilitados, MariaDB asegurada, usuario propio con permisos limitados |
| Instalación y configuración de WordPress | 15 % | wp-config con claves generadas, permisos correctos, enlaces permanentes, ajustes iniciales |
| Estructura y contenidos del sitio | 25 % | Todas las páginas, menú, entradas con categorías, textos propios y coherentes con la empresa |
| Diseño y usabilidad | 15 % | Identidad visual coherente, legibilidad, imágenes optimizadas, adaptación a móvil |
| Plugins, usuarios y copia de seguridad | 10 % | Formulario y mapa funcionando, roles correctos, exportación y volcado válidos |
| Memoria técnica | 10 % | Capturas de los 4 puntos de control, comandos explicados, problemas encontrados y cómo se resolvieron |

Cada criterio se califica de 0 a 10 y se aplica su peso. Un criterio por debajo de 5 en las partes técnicas (las tres primeras filas) impide aprobar la práctica, porque sin servidor no hay sitio que evaluar.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| El navegador no carga la web | Falta la regla HTTP 80 o el navegador fuerza `https://` | Revisar el grupo de seguridad y escribir `http://` delante de la IP |
| La web sale sin estilos o redirige a otra IP tras reiniciar el laboratorio | La IP pública cambió y WordPress guarda la antigua | Asociar una IP elástica y actualizar la URL en MariaDB (comando bajo la tabla) |
| «Error al establecer una conexión con la base de datos» | Datos erróneos en `wp-config.php` o MariaDB parado | Revisar nombre, usuario y contraseña; `sudo systemctl start mariadb` |
| WordPress pide datos FTP al instalar un plugin | Los ficheros no pertenecen a `apache` | Repetir el `chown` de la parte 4 |
| Las páginas dan error 404 salvo la portada | `AllowOverride` sigue en `None` | Repetir el `sed` de la parte 4 y reiniciar `httpd` |
| SSH: «Permission denied (publickey)» o «UNPROTECTED PRIVATE KEY» | Usuario o clave incorrectos, o permisos de la clave | Usuario `ec2-user`, clave `labsuser.pem`, `chmod 400` |
| No deja subir imágenes de más de 2 MB | Límite por defecto de PHP | En `/etc/php.ini`: `upload_max_filesize = 64M` y `post_max_size = 64M`; reiniciar `php-fpm` |

Actualizar la URL del sitio cuando ha cambiado la IP (dentro de `sudo mysql -u root -p`):

```sql
USE wordpress;
UPDATE wp_options SET option_value = 'http://NUEVA_IP'
  WHERE option_name IN ('siteurl', 'home');
```

## Notas para la profesora

- La sesión del Learner Lab dura 4 horas. Al terminar, las instancias se detienen pero conservan los datos. Al volver a pulsar Start Lab, conviene comprobar en EC2 que la instancia está «En ejecución».
- Cada alumno tiene un crédito limitado que se ve en el panel del laboratorio. Una `t3.micro` cuesta del orden de 0,01 $ por hora, así que la práctica consume muy poco si no se lanzan instancias grandes.
- Las IP públicas (también las elásticas) tienen un pequeño coste por hora mientras existen. Al cerrar el curso, que cada alumno termine la instancia y libere la IP elástica.
- Para revisar los sitios, basta con el usuario Editor de cada alumno. El laboratorio del alumno debe estar iniciado en el momento de la revisión, así que conviene fijar una franja de corrección en clase.
- Esta guía usa Amazon Linux 2023 porque es la AMI por defecto y la que documenta AWS. En Ubuntu cambian el gestor de paquetes (`apt`), el usuario (`ubuntu`, `www-data`) y la ruta de Apache (`/etc/apache2`).
