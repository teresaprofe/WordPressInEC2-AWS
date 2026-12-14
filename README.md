# WordPress en AWS y web del Proyecto Intermodular (PI)

- [Datos generales](#datos-generales)
- [Parte 1. Lanzar la instancia EC2 en el Learner Lab](#parte-1-lanzar-la-instancia-ec2-en-el-learner-lab)
- [Parte 2. Conexión SSH e instalación de la pila LAMP](#parte-2-conexión-ssh-e-instalación-de-la-pila-lamp)
- [Parte 3. Base de datos y usuario para WordPress](#parte-3-base-de-datos-y-usuario-para-wordpress)
- [Parte 4. Descarga, configuración e instalación de WordPress](#parte-4-descarga-configuración-e-instalación-de-wordpress)
- [Parte 5. Primeros pasos con WordPress](#parte-5-primeros-pasos-con-wordpress)
- [Parte 6. Sitio web del Proyecto Intermodular](#parte-6-sitio-web-del-proyecto-intermodular)
- [Entrega](#Entrega)

## Introducción

Cada alumno o alumna va a instalar su propio WordPress sobre una pila LAMP en una instancia EC2 con Amazon Linux 2023, dentro del Learner Lab de AWS Academy. Después lo usará para construir el sitio web de su Proyecto Intermodular (PI).&#32;

Esta guía usa Amazon Linux 2023 porque es la AMI por defecto y la que documenta AWS. En Ubuntu cambian el gestor de paquetes (`apt`), el usuario (`ubuntu`, `www-data`) y la ruta de Apache (`/etc/apache2`).

| Fase | Contenido | Sesiones orientativas (55 min) |
| --- | --- | --- |
| Partes 1–4 | Instancia EC2, pila LAMP, base de datos e instalación de WordPress | 3 |
| Parte 5 | Primeros pasos con el panel de WordPress | 1–2 |
| Parte 6 | Sitio web del Proyecto Intermodular | 5–6 |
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

Dentro de la consola de MariaDB (cambia la contraseña por una tuya y anótala para la parte 4). Sustituye «tunombre» por tu nombre en minúsculas y sin tildes, por ejemplo wp-lucia. Como lleva guion, escríbelo siempre entre comillas simples en SQL:

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wp-tunombre'@'localhost' IDENTIFIED BY 'Cambia_Esta_Clave_2026';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp-tunombre'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;
EXIT;
```

**Punto de control 3:** captura de la salida de `SHOW DATABASES;` y de `SHOW GRANTS FOR 'wp-tunombre'@'localhost';`. En la memoria, explica por qué no se usa root.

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
define( 'DB_USER', 'wp-tunombre' );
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
- Título del sitio: nombre del Proyecto Intermodular.
- Usuario administrador: distinto de `admin`, con contraseña robusta.
- Correo: el tuyo del centro.
- Visibilidad: marca **Disuadir a los motores de búsqueda de indexar este sitio**.

**6. Ajustes iniciales** en el panel:

- Ajustes → Generales: zona horaria **Madrid**, formato de fecha español.
- Ajustes → Enlaces permanentes: **Nombre de la entrada**.
- Borra la entrada «¡Hola, mundo!», la página de ejemplo y los plugins que no uses.

**Punto de control 4:** captura del sitio en el navegador con la IP visible, del panel de administración y de Ajustes → Enlaces permanentes.

## Parte 5. Primeros pasos con WordPress

Antes de crear el sitio del Proyecto Intermodular, cada alumno o alumna recorre el panel de administración con contenido de prueba que borrará al final. Son 1–2 sesiones y no hace falta ningún conocimiento previo de WordPress.

**1. Entrar al panel.** Abre `http://IP_ELASTICA/wp-admin` e inicia sesión con el usuario administrador. La barra negra superior permite saltar del panel al sitio público (nombre del sitio → **Visitar sitio**) y volver (**Escritorio**). Prueba a ir y volver dos veces.

**2. Conocer el menú lateral.**

| Menú | Para qué sirve |
| --- | --- |
| Escritorio | Resumen del sitio y avisos de actualizaciones |
| Entradas | Noticias o artículos con fecha, categorías y etiquetas |
| Medios | Biblioteca de imágenes, PDF y otros archivos subidos |
| Páginas | Contenido fijo: Inicio, Quiénes somos, Contacto… |
| Comentarios | Moderar lo que escriben los visitantes |
| Apariencia | Tema, editor del sitio, menús, colores y tipografías |
| Plugins | Añadir funciones nuevas (formularios, mapas, seguridad…) |
| Usuarios | Cuentas de acceso y sus roles |
| Ajustes | Configuración general, portada, enlaces permanentes |

**3. Diferenciar entradas y páginas.** Es el concepto clave de WordPress. Las **entradas** tienen fecha, se ordenan de la más reciente a la más antigua y se agrupan por categorías: son el blog o las noticias. Las **páginas** no tienen fecha y forman la estructura fija del sitio que aparece en el menú.

**4. Crear una entrada con el editor de bloques.** Entradas → **Añadir nueva entrada**.

1. Escribe un título: «Entrada de prueba».
2. Haz clic debajo y escribe un párrafo. Cada párrafo, imagen o título es un **bloque**.
3. En una línea vacía escribe `/` y elige **Encabezado**; repite con `/lista` y `/imagen`.
4. Selecciona un bloque y mira la barra que aparece encima: moverlo, cambiar alineación, borrarlo (⋮ → Eliminar).
5. En el panel derecho, pestaña **Entrada**, asigna una categoría nueva («Pruebas») y dos etiquetas.
6. Pulsa **Guardar borrador**, después **Vista previa** y, por último, **Publicar**.
7. Visita el sitio y localiza tu entrada.

**5. Crear una página.** Páginas → **Añadir nueva página** → título «Página de prueba», un párrafo y un bloque **Botones**. Publícala.

**6. Usar la biblioteca de medios.** Medios → **Añadir nuevo archivo** → sube una imagen. Ábrela y rellena el **texto alternativo** (describe la imagen para personas que usan lectores de pantalla y para buscadores).

**7. Personalizar la apariencia.** Apariencia → **Editor**:

- **Navegación:** añade la «Página de prueba» al menú.
- **Estilos:** cambia la paleta de colores y la tipografía, guarda y mira el sitio.
- **Plantillas:** abre la plantilla «Entradas individuales» solo para ver cómo está hecha, sin guardar.
- Vuelve a los estilos originales desde Estilos → ⋮ → **Restablecer**.

**8. Instalar y quitar un plugin.** Plugins → **Añadir nuevo plugin** → busca «Contact Form 7» → **Instalar ahora** → **Activar**. Comprueba que aparece el menú «Contacto». Después **Desactívalo** y **Bórralo**: así se ve el ciclo completo.

**9. Gestionar usuarios y roles.** Usuarios → **Añadir nuevo usuario** → crea `prueba` con rol **Colaborador**. Abre una ventana de incógnito, entra con él y comprueba qué menús ve.

| Rol | Qué puede hacer |
| --- | --- |
| Administrador | Todo, incluidos temas, plugins y usuarios |
| Editor | Publicar y editar cualquier entrada o página |
| Autor | Publicar y editar solo sus propias entradas |
| Colaborador | Escribir entradas, pero no publicarlas |
| Suscriptor | Solo gestionar su perfil |

**10. Revisar los ajustes básicos.** Ajustes → **Lectura**: prueba a poner la «Página de prueba» como portada estática y visita el sitio; después vuelve a «Tus últimas entradas».

**Comprobación final (lista para marcar)**

- [ ] Sé ir del panel al sitio público y volver.
- [ ] He publicado una entrada con encabezado, lista, imagen, categoría y etiquetas.
- [ ] He publicado una página y la he añadido al menú.
- [ ] He subido una imagen con texto alternativo.
- [ ] He instalado, activado, desactivado y borrado un plugin.
- [ ] He creado un usuario y he comprobado sus permisos.

**Limpieza:** borra la entrada, la página, la categoría «Pruebas» y el usuario `prueba`, y vacía la papelera.

**Punto de control 5:** captura de la entrada de prueba publicada en el sitio y de la vista del panel con el usuario Colaborador.

## Parte 6. Sitio web del Proyecto Intermodular

Con WordPress ya instalado, cada alumno o alumna crea el sitio web de su Proyecto Intermodular (PI): presentación del proyecto, objetivos, servicios o productos y datos de contacto.

**Ficha del Proyecto Intermodular.** Antes de empezar, entrega a la profesora una ficha breve: nombre del proyecto, finalidad, público objetivo, 3 servicios, productos o secciones principales y paleta de colores propuesta. El proyecto es ficticio: inventa el nombre, el logotipo, la dirección y los datos de contacto, sin usar marcas ni datos de empresas reales. El sitio debe dejar claro que es un ejercicio de clase: añade en el pie el texto «Sitio de prácticas del ciclo SMR, proyecto ficticio» y mantén activada la opción de disuadir a los buscadores. No publiques datos personales de nadie.

**Descarga e instalación de una plantilla gratuita.** El sitio debe usar una plantilla (tema) descargada de internet, no la que trae WordPress por defecto.

1. Busca la plantilla en el directorio oficial [wordpress.org/themes](https://wordpress.org/themes/), que solo publica temas gratuitos revisados. Filtra por la temática de tu proyecto y mira la **Vista previa** antes de elegir.
2. Pulsa **Descargar** en la ficha del tema: obtendrás un fichero `.zip`. No lo descomprimas.
3. Sube el límite de tamaño de PHP, porque por defecto es de 2 MB y muchas plantillas ocupan más. Por SSH:

```bash
sudo sed -i 's/^upload_max_filesize = .*/upload_max_filesize = 64M/; s/^post_max_size = .*/post_max_size = 64M/' /etc/php.ini
sudo systemctl restart php-fpm
```

4. En el panel: Apariencia → Temas → **Añadir nuevo tema** → **Subir tema** → elige el `.zip` → **Instalar ahora** → **Activar**.
5. Comprueba el resultado en el sitio público. Si la plantilla recomienda plugins o importar contenido de demostración, instálalos solo si los vas a usar.

No descargues nunca temas de pago «gratis» («nulled») de webs no oficiales: suelen llevar código malicioso. En la memoria, indica el nombre de la plantilla, su enlace y por qué la elegiste.

*Para ampliar (opcional):* instalarla por terminal, descargándola con `wget` en `/tmp`, descomprimiéndola con `unzip` en `/var/www/html/wp-content/themes/` y repitiendo el `chown` de la parte 4. Después se activa desde Apariencia → Temas.

**Requisitos mínimos**

- [ ] Plantilla gratuita descargada e instalada, personalizada desde Apariencia → Editor o Apariencia → Personalizar (según la plantilla): logotipo, colores, tipografía, cabecera y pie con datos de contacto y horario.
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
mysqldump -u wp-tunombre -p wordpress > ~/copia_wordpress.sql
```

**Ampliaciones opcionales:** catálogo con WooCommerce (sin pasarela de pago real), sitio en dos idiomas o una página de preguntas frecuentes con bloques desplegables.

Nota: el formulario de contacto se mostrará y validará los campos, pero es probable que los correos no lleguen. AWS limita el envío por el puerto 25 desde EC2 y no hay un servidor SMTP configurado. Basta con demostrar que el formulario funciona.

## Entrega
