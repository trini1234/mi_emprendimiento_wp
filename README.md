# Lash Beauty · Sitio WordPress

- **Sitio en producción:** https://proyectolashbeauty.infinityfree.me
- **Prototipo en Stitch:** https://stitch.withgoogle.com/projects/9899201528685661057
- **Repo del Parcial 02:** https://github.com/trini1234/mi-emprendimiento
- **Autora:** Maria Aguilo - Sección 1

## Contexto de la web

Lash Beauty es mi emprendimiento de servicios de pestañas en Valparaíso:
mega volumen, efecto anime y lifting. Le vendo a mujeres que quieren
una mirada cuidada y natural, y que necesitan reservar hora de forma
simple. El sitio resuelve la duda de "qué servicio elijo y cuánto
cuesta", y busca que la persona haga clic en "Reserva tu hora" o
contacte por el formulario.

## Mi tema

- [ ] **Tema propio:** (no aplica)
- [x] **Tema descargado:** Neve 4.2.20 · https://wordpress.org/themes/neve/

## Instrucciones si uso un tema descargado

### Requisitos del tema

| Dato | Mi tema |
|---|---|
| Nombre y enlace a la ficha | Neve · https://wordpress.org/themes/neve/ |
| Gratis o de pago | Gratis (versión free; existe una versión Pro que no uso) |
| Tipo (clásico o de bloques) | Clásico, compatible con el editor de bloques |
| Versión de WordPress que requiere | Mínima: 5.5 (mi sitio usa 7.1.5) |
| Versión de PHP que requiere | Mínima: 7.0 (mi hosting usa una versión superior) |
| Plugins que necesita (si alguno) | Ninguno obligatorio |
| Licencia | GPLv2 o posterior |

### Cómo llevé mi sitio de Local a producción

No logré usar Local para llevar el sitio: sus botones "WP Admin" y
"Open site" no abrían, así que construí el home directamente en
producción (ver `proyecto/examen.md`). Por eso no usé un plugin de
migración.

## Respaldo y reinstalación en otro servidor

**Qué respaldar:**

- Los archivos de WordPress (tema, plugins, imágenes subidas).
- La base de datos (páginas, entradas, menús, configuración).

**Cómo respaldé mi sitio:** intenté BackWPup, pero no inició en el hosting
gratuito (aviso de WP-Cron). Exporté la base de datos con phpMyAdmin el
11/12/2026: [Ver respaldo](proyecto/if0_43238252_wp796.sql.zip)

**Cómo lo reinstalo en un servidor nuevo:**

1. **Requisitos del servidor:** PHP 8.x, MySQL y WordPress 7.x.
2. **Instalar WordPress limpio:** con Softaculous o instalación manual.
3. **Restaurar el respaldo:** en phpMyAdmin, **Importar** el archivo `.sql`
   (descomprimiendo antes el `.zip`).
4. **Ajustar:** enlaces permanentes, URL del sitio, menú y página de inicio.
5. **Probar:** que se vean el sitio, las imágenes y el formulario de
   contacto con un mensaje de prueba.

**Problemas que tuve y cómo los resolví:** BackWPup no arrancó, así que
usé phpMyAdmin. El respaldo incluye solo la base de datos; las imágenes
(carpeta `wp-content/uploads`) habría que volver a subirlas.

## Plugins instalados

| Plugin | Para qué lo uso | Gratis o de pago | Versión |
|---|---|---|---|
| Forminator | Formulario de contacto | Gratis | 1.58.6 |
| Akismet Anti-spam | Protección contra spam | Gratis | 5.7.2 |
| Antispam Bee | Protección contra spam | Gratis | 2.11.13 |
| FluentSMTP | Envío de correos del formulario | Gratis | 2.4.5 |
| BackWPup | Respaldo (no logró iniciar en el hosting gratuito) | Gratis | 5.7.8 |
| Loginizer | Seguridad: bloquea intentos de acceso | Gratis | 2.1.2 |
| Loginizer Pro | Seguridad (instalado por el hosting) | Incluido por el hosting | 2.1.2 |
| Yoast SEO | SEO | Gratis | Versión 28.8 |
| Smush | Optimización de imágenes | Gratis | 4.3.7 |

## Páginas y entradas

- **Páginas:** Inicio, Nosotras, Blog, Contacto, Política de privacidad,
  Política de cookies.
- **Entradas del blog:**
  
-Lifting de pestañas: qué es y qué beneficios tiene

-Extensiones clásicas, híbridas o volumen: ¿cuál es para ti?

-Cómo cuidar tus extensiones de pestañas para que duren más

## Cómo me organicé

Mi plan y mi plan B están en [decisiones.md](proyecto/decisiones.md).

## Plan de continuidad y rendimiento

- **Plan de continuidad (etapa 2 de mi web):** [plan-continuidad.md](proyecto/plan-continuidad.md)
- **Análisis de rendimiento con Lighthouse:** [examen.md](proyecto/examen.md)
  (Rendimiento 94, Accesibilidad 100, Buenas prácticas 100, SEO 100)

## Uso de IA

- **Claude:** lo usé para planificar el home paso a paso, mejorar
  imágenes y Lighthouse, redactar políticas y corregir errores. Ajusté yo
  los servicios (mega volumen, efecto anime y lifting), los textos y los
  colores. Los prompts están en `proyecto/prompts/`.

