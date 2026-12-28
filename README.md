# Taboada static campaign site

Sitio web estatico para contenido publico de Santiago Taboada/PAN con paginas HTML
pre-renderizadas, assets vendorizados y endpoints PHP heredados para formularios,
busqueda y reCAPTCHA.

## Estructura

| Ruta | Proposito |
| --- | --- |
| `index.html` | Landing principal con navbar responsive, carrusel Swiper, secciones informativas y enlaces sociales. |
| `about.html` | Pagina "Formulario" con captura demografica en HTML. El formulario apunta a `formulario.jsp`, que no existe en este repo. |
| `typography.html` | Pagina "Graficas" con tablas, componentes de plantilla y un formulario RD Mailform de suscripcion. |
| `contacts.html` | Pagina "CU" con tabla de control de usuarios de ejemplo, mapa embebido y formulario RD Mailform de contacto. |
| `css/` | Bootstrap, estilos de la plantilla, estilos de fuentes y ajustes de menu. |
| `js/` | Dependencias vendorizadas/minificadas y `script.js`, que inicializa navbar, Swiper, parallax, mapas, validacion, reCAPTCHA y RD Mailform. |
| `images/` y `fonts/` | Imagenes, logos, iconos y fuentes consumidos directamente desde los HTML/CSS. |
| `bat/` | Scripts PHP heredados para correo, busqueda local y reCAPTCHA. Incluye copias vendorizadas de PHPMailer y ReCaptcha. |

## Ejecucion local

Para revisar solo las paginas estaticas:

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000/index.html`.

Para probar rutas PHP desde `bat/`, usar un servidor con PHP:

```bash
php -S 0.0.0.0:8000
```

Notas:

- `bat/rd-mailform.php` rechaza IPs `127.*` y `192.168.*` con `MF002`, por lo que el envio de correo no funciona en localhost sin cambiar esa guarda.
- El formulario de `about.html` envia a `formulario.jsp`; no hay backend JSP en el repositorio, asi que actualmente solo se puede revisar el marcado del formulario.
- Las fuentes de Google, reCAPTCHA y algunos avatares/mapas dependen de servicios externos; sin red, la maqueta puede renderizar con fuentes o recursos de respaldo.

## Formularios y flujos backend

### Captura demografica (`about.html`)

Campos verificados en el HTML:

- `nombre`, `edad`, `civ`, `telefono`, `email`
- `alcaldia`, `colonia`, `seccion`, `ocr`
- `hogar`, `viviendo`, `fundacion`

El formulario usa `required` en la mayoria de campos, pero no define `method`; por defecto el navegador enviara `GET` a `formulario.jsp`. Si se implementa el backend, definir explicitamente `method="post"` cuando los datos no deban quedar en URL, y agregar el endpoint al repo o documentar el servicio externo que lo atiende.

### RD Mailform (`typography.html`, `contacts.html`)

Los formularios con clase `rd-mailform` son interceptados por `js/script.js`:

1. Valida inputs con atributos `data-constraints` cuando existan.
2. Si hay un bloque `.recaptcha`, carga Google reCAPTCHA y valida contra `bat/reCaptcha.php`.
3. Envia por AJAX a `bat/rd-mailform.php`.
4. Muestra el resultado en `#form-output-global` usando codigos `MF000` a `MF255`.

`bat/rd-mailform.php`:

- Lee `bat/rd-mailform.config.json`.
- Construye el mensaje con `bat/rd-mailform.tpl`.
- Acepta `form-type` (`contact`, `subscribe`, `order`) para elegir asunto.
- Usa PHPMailer; puede enviar via `mail()` o SMTP segun `useSmtp`.
- Adjunta un archivo si el campo `file` llega en `$_FILES`.

Antes de usar en produccion:

- Reemplazar los valores demo de destinatario/SMTP en `bat/rd-mailform.config.json`.
- Mover credenciales y llaves de reCAPTCHA fuera del codigo versionado o rotarlas al desplegar.
- Confirmar que el servidor tiene PHP y funcion de correo/SMTP habilitada.
- Revisar que `From` no use un destinatario generico si el proveedor SMTP exige dominios verificados.

### Busqueda local (`bat/rd-search.php`)

`rd-search.php` recibe `s`, `filter` y `template` por query string, busca en archivos `html`/`htm` desde el directorio padre y devuelve HTML con resultados. Si se expone publicamente, validar y limitar parametros para evitar expresiones costosas o resultados inesperados.

## Cambios frecuentes

### Actualizar contenido o navegacion

1. Editar el HTML correspondiente (`index.html`, `about.html`, `typography.html`, `contacts.html`).
2. Mantener sincronizados los items del navbar en las cuatro paginas.
3. Reusar imagenes desde `images/` y verificar nombres con la misma capitalizacion que en Linux.
4. Cargar la pagina localmente y revisar consola del navegador si algun plugin no inicializa.

### Agregar una imagen

1. Optimizarla antes de versionarla; el repo ya contiene imagenes grandes.
2. Guardarla bajo `images/` en el subdirectorio adecuado.
3. Referenciarla con ruta relativa, por ejemplo `images/jpg/nueva-imagen.jpg`.
4. Verificar que no se agreguen archivos fuente comprimidos innecesarios (`.zip`, `.eps`) salvo que sean requeridos.

### Publicar

El sitio puede servirse como contenido estatico si no se usan formularios PHP. Si se requieren `bat/*.php`, desplegar en un hosting con PHP. En plataformas que esperan un proceso HTTP, el servidor debe escuchar en `0.0.0.0:$PORT`.

## Checklist de verificacion

- [ ] `index.html`, `about.html`, `typography.html` y `contacts.html` cargan sin rutas rotas visibles.
- [ ] Navbar y footer apuntan a las paginas correctas en las cuatro vistas.
- [ ] Carrusel, parallax y navbar responsive funcionan tras cargar `js/core.min.js` y `js/script.js`.
- [ ] El formulario de `about.html` tiene backend real o el destino `formulario.jsp` queda documentado como pendiente.
- [ ] RD Mailform devuelve `MF000` en un entorno con PHP/correo configurado.
- [ ] reCAPTCHA esta configurado con llaves vigentes y no expuestas en documentacion publica.
- [ ] No se suben secretos, archivos temporales ni assets pesados sin optimizar.

## Pitfalls conocidos

- `about.html` referencia un backend JSP ausente; no esperar persistencia de datos desde este repo.
- `contacts.html` contiene datos de usuarios y ubicacion de mapa de ejemplo; reemplazarlos antes de una publicacion real.
- `rd-mailform.config.json` trae valores demo; dejarlo asi provoca errores de envio o correo a destinatarios incorrectos.
- `rd-mailform.php` bloquea pruebas desde localhost con `MF002`.
- Los nombres de assets son sensibles a mayusculas/minusculas en Linux.
