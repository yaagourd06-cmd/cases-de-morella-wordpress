# Cases de Morella · Web nueva en WordPress

Paquete con dos piezas que se instalan en el WordPress de vuestro hosting:

- **`cases-de-morella.zip`**: el tema, con el mismo diseño que la demo.
- **`cdm-core.zip`**: el plugin «Cases de Morella · Núcleo». Gestiona las fichas de alojamientos, las reservas de Ruralgest, las URLs antiguas, las redirecciones 301, Analytics, Search Console y el aviso de cookies.

Las fichas y los ajustes se guardan en el plugin, no en el tema. Así, si algún día se cambia el diseño, no se pierde nada.

Requisitos: WordPress 6.3 o superior y PHP 7.4 o superior (recomendado PHP 8.1 o superior).

---

## 1. Qué cubre de lo que pedisteis

| Requisito | Dónde está |
|---|---|
| WordPress en vuestro hosting, administrador total | Tema y plugin estándar. Sin código estático ni GitHub Pages. |
| Todo editable sin tocar código | **Alojamientos** (fichas, fotos, datos), **Páginas**, **Entradas** (guías) y **Cases de Morella → Ajustes** (teléfono, portada, textos, subdominio, analítica). |
| Entorno de pruebas (staging) | Paso 2 de esta guía. |
| Dominio principal con los 11 alojamientos propios y guías | Portada, listado `/alojamientos/` y fichas, más la categoría «Guías». |
| Web actual movida intacta a un subdominio y enlazada | Paso 5, y el bloque «Más alojamientos en els Ports» (portada, fichas, listado, 404 y pie). |
| Buscador y calendarios de Ruralgest | **Ajustes → Reservas (Ruralgest)** para el buscador de portada, y la caja «Reservas (Ruralgest)» en cada ficha. |
| Buscador filtrado solo a los 11 propios | Se pega aquí el código filtrado que os dé Ruralgest. En el subdominio sigue el buscador actual. |
| Mismas URLs para los 11 alojamientos y las páginas que se quedan | Campo **«URL actual»** de cada ficha y página: se sirve exactamente en esa dirección, sin redirección. |
| 301 de los alojamientos que salen al subdominio | **Cases de Morella → Redirecciones** (lista, importar o exportar CSV y comprobador). |
| Detectar URLs olvidadas | Registro de errores 404 en la misma pantalla. |
| Google Analytics y Search Console | **Ajustes → Analítica y Google**. GA4 solo se carga si el visitante acepta las cookies. |
| Aviso legal, privacidad y cookies adaptados | Páginas creadas al activar el tema, con aviso de cookies y botón «Cambiar preferencias». |
| Copia de seguridad y credenciales | Pasos 1 y 7. |

---

## 2. Montaje en staging (antes de tocar la web real)

1. **Copia de seguridad completa** de la web actual: archivos y base de datos. Desde el panel del hosting o con UpdraftPlus. Guardadla fuera del servidor.
2. **Inventario de URLs actuales.** Rellenad `inventario-urls.csv` con todas las direcciones de la web de hoy y qué pasa con cada una:
   - **se queda**: alojamiento propio o página que sigue en el dominio principal;
   - **subdominio**: pasa a la web del catálogo;
   - **eliminar**.

   Sacad las URLs de Search Console (*Indexación → Páginas*) y del sitemap actual.
3. **Crear el staging en el hosting.** La mayoría de hostings lo tienen en un clic (SiteGround, Raiola, Webempresa, cPanel con Softaculous...). Si no, cread un subdominio tipo `staging.casesdemorella.com` con un WordPress nuevo.
4. **Proteger el staging.** Activad *Ajustes → Lectura → Disuadir a los motores de búsqueda* y, si el hosting lo permite, protegedlo con contraseña.
5. En el staging:
   1. Subid e instalad el plugin `cdm-core.zip` (*Plugins → Añadir nuevo → Subir*) y activadlo.
   2. Subid e instalad el tema `cases-de-morella.zip` (*Apariencia → Temas → Añadir*) y activadlo. Se crean solas las páginas Contacto, Descubre Morella, Aviso legal, Privacidad y Cookies.
   3. En *Ajustes → Enlaces permanentes*, elegid **«Nombre de la entrada»** y guardad.

## 3. Contenido

- **Cases de Morella → Ajustes**: datos de empresa, foto y textos de portada, ventajas, subdominio y analítica.
- **Alojamientos → Tipos**: por ejemplo Casa rural y Apartamento.
- **Alojamientos → Añadir alojamiento** (uno por cada uno de los 11):
  - Título, texto largo (editor), **Extracto** (resumen de la tarjeta) e **Imagen destacada** (foto principal).
  - **Datos de la ficha**: ubicación corta, etiqueta, plazas, habitaciones, baños, precio desde, dirección del mapa, opciones (mascotas, solo adultos, mostrar en portada), qué incluye y «bueno saber».
  - **Galería de fotos**: se pueden arrastrar para ordenarlas.
  - **Reservas (Ruralgest)**: URL actual de la ficha, código del calendario y enlace de reserva.
  - **Atributos → Orden**: el número fija el orden en el listado.
- **Entradas** con la categoría **«Guías»** (slug `guias`): salen en la portada como guías de Morella.
- **Apariencia → Menús**: menú principal y menú del pie. Si no se crean, el tema muestra uno automático.
- **Apariencia → Personalizar → Identidad del sitio**: logo, icono y lema (el lema sale bajo el nombre).

## 4. Ruralgest

1. Pedid a Ruralgest:
   - el código del **buscador** para el dominio principal, **filtrado solo a vuestros 11 alojamientos**;
   - el código o enlace del **calendario o reserva** de cada uno de los 11;
   - si su integración usa una página de resultados, el código de esa página.
2. Pegad el buscador en *Ajustes → Reservas (Ruralgest)*. También se puede poner en cualquier página con `[cdm_buscador]`.
3. Si hay página de resultados:
   1. Cread una página «Reserva» con `[cdm_resultados]` dentro.
   2. Pegad el código de resultados en *Ajustes → Reservas (Ruralgest)*.
   3. Elegid esa página en «Página de resultados de reserva».
4. En cada ficha, pegad el código o shortcode del calendario en «Calendario / widget de Ruralgest».
5. Si usáis un plugin oficial de Ruralgest, sus shortcodes funcionan en esos mismos campos.

Los campos de código solo los puede cambiar un administrador.

## 5. URLs, subdominio y redirecciones 301

1. **Alojamientos y páginas que se quedan.** Pegad su dirección actual en el campo **«URL actual»**, por ejemplo `/casa-rural-zaporta.html`. La web nueva la sirve exactamente igual (código 200, sin redirección), y los enlaces internos ya apuntan a ella.
2. **Mover la web actual al subdominio.**
   1. Cread el subdominio (por ejemplo `alojamientos.casesdemorella.com`) en el hosting.
   2. Copiad allí la web actual con un plugin de migración (Duplicator, All-in-One WP Migration) o con la herramienta de clonado del hosting.
   3. Si es WordPress, cambiad la dirección del sitio a la del subdominio (Search Replace DB o WP-CLI `wp search-replace`).
   4. Comprobad que su buscador de Ruralgest sigue funcionando con todo el catálogo.
   5. En *Ajustes → Resto del catálogo*, poned la dirección del subdominio.
3. **Redirecciones** (*Cases de Morella → Redirecciones*). Una línea por cada URL que sale del dominio principal:

   ```
   /casa-ejemplo.html https://alojamientos.casesdemorella.com/casa-ejemplo.html
   ```

   - Una carpeta entera se redirige con `*`: `/refugios/* https://alojamientos.casesdemorella.com/refugios/*`
   - También se pueden importar desde CSV (columnas `origen,destino,codigo`), con `redirecciones-plantilla.csv` como base.
4. Probad cada dirección del inventario con el **comprobador** de esa pantalla. Debe salir «se sirve en la misma dirección» o «redirige con 301 a...». Nunca «daría error 404».
5. Si se prefiere hacer las 301 en el servidor, el botón «Descargar CSV» exporta la lista para pasarla a `.htaccess` o Nginx.

## 6. Analítica, Search Console y cookies

- **GA4**: pegad vuestro ID actual (`G-...`) en *Ajustes → Analítica y Google*. Así se mantiene el histórico.
- **Search Console**: pegad el código de verificación actual. Si se verificó por DNS, no hace falta nada.
- Si usabais Google Tag Manager u otra etiqueta, pegadla en «Código adicional en `<head>`». Si pone cookies, ha de cargarse solo con consentimiento; se puede adaptar.
- Revisad y completad los textos de Aviso legal, Privacidad y Cookies. Los datos de empresa se rellenan solos desde *Ajustes* con `[cdm_dato campo="..."]`.

## 7. Publicación

1. Revisión completa en staging: móvil y ordenador, las 11 fichas, el buscador, cada calendario, el comprobador de URLs y el aviso de cookies.
2. **Nueva copia de seguridad** de la web actual, justo antes del cambio.
3. Pasar el staging a producción con «Push to live» del hosting o un plugin de migración, y cambiar la URL a `https://casesdemorella.com`.
4. Desactivar *Disuadir a los motores de búsqueda*.
5. Volver a guardar *Ajustes → Enlaces permanentes*.
6. En Search Console, enviar el sitemap nuevo (`/wp-sitemap.xml`) y vigilar *Indexación → Páginas* durante 2 a 4 semanas.
7. Revisar el **registro de 404** de *Redirecciones* los días siguientes y añadir lo que falte.
8. Entregar credenciales de administrador de los dos WordPress (principal y subdominio) y la ubicación de las copias de seguridad.

---

## Atajos útiles

| Shortcode | Qué muestra |
|---|---|
| `[cdm_buscador]` | Buscador de Ruralgest |
| `[cdm_resultados]` | Zona de resultados de Ruralgest |
| `[cdm_dato campo="telefono"]` | Un dato de empresa. Valen `telefono`, `email`, `direccion`, `razon_social`, `cif`, `registro` y `horario`. |
| `[cdm_cookies_preferencias]` | Enlace para cambiar las preferencias de cookies |
