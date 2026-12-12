# Plantilla: `decisiones.md`

Copia este contenido en un archivo `decisiones.md` en la carpeta `proyecto/` de tu repo y complétalo. Es la **Sumativa 2** (25 pts), y en el checkpoint (18 nov) lo corriges. Sin informe largo.

---

## ⭐ Mi tema (destacado)

- **Tema:** Neve (camino 1: tema de WordPress)
- **Obtenido de:** https://wordpress.org/themes/neve/
- **Versión:** 4.2.20
- **Probado hasta:** - WordPress 7.0.2 (versión con la que lo probé en mi sitio, funcionando sin errores)
- **Costo:** gratuito, versión free
- **Soporta lo que mi sitio necesita:** sitio de servicios, galería de resultados, formulario de contacto y página de inicio fija

**Justificación:**
Elegí Neve porque es liviano, se ve bien en celular y me permite armar
el hero, los servicios y la galería con bloques del editor, sin plugins
nuevos.

## Cambio respecto al prototipo

Mi prototipo de Stitch muestra una tienda con carrito, pero mi
emprendimiento ofrece solo servicios de pestañas: Mega volumen, Efecto
anime y Lifting. Por eso mantuve las mismas secciones y el mismo orden,
pero las categorías de productos pasaron a 3 tipos de servicio, los
productos destacados a servicios con botón "Reservar", y quité el envío
y el descuento por compra porque no aplican.


# Decisiones de mi sitio

**Emprendimiento:** Brote
**Fecha:** 25 de noviembre · **Última corrección:** (fecha)

## 1. Plugins (10 pts)

Al menos **5 plugins**, cada uno vale 2 pts. **SEO** y **contacto** son obligatorios; los otros 3 los eliges según lo que necesita tu sitio (parte de `docs/03-funcionalidades.md`). Guía: `guia-investigar-plugins.md`.

| # | Funcionalidad | Plugin | Gratis o de pago | Qué incluye la versión gratis | Probado hasta (WP) | Requiere PHP | ¿Funciona con tema propio? | Enlace a la ficha |
|---|---|---|---|---|---|---|---|---|
| 1 | Aparecer en Google ("pestañas Valparaíso") | Yoast SEO (obligatorio) | Gratis, con Premium opcional | Análisis SEO y de legibilidad por página, títulos y meta descripciones, sitemap XML y datos de schema. Lo de pago (Premium) añade redirecciones, sugerencias de enlaces internos y herramientas de IA. | 7.1.4 | 7.4 o superior | Sí, si el tema llama a wp_head() | https://wordpress.org/plugins/wordpress-seo/ |
| 2 | Formulario para que las clientas pidan hora o consulten | Forminator Forms – Contact Form, Payment Form & Custom Form Builder (obligatorio) | Gratis, con versión Pro de pago | Formularios con editor de arrastrar y soltar, plantillas, encuestas, calculadoras y más de 1000 integraciones. Pro añade campos y extensiones extra (PDF, suscripciones con Stripe). En la fase 1 solo uso el formulario de contacto. | 7.0.1 | 7.4 o superior | Sí, si el tema llama a wp_footer() | https://wordpress.org/plugins/forminator/ |
| 3 | Bloquear spam en el formulario y los comentarios | Akismet Anti-spam: Spam Protection | Gratis solo para uso personal; un negocio probablemente necesita plan de pago | Revisa los envíos y comentarios contra una base global de spam y filtra los sospechosos. | 7.1.4 | 7.2 o superior | Sí | https://wordpress.org/plugins/akismet/ |
| 4 | Copia de seguridad del sitio por si algo se rompe | BackWPup – Plugin de copia de seguridad y restauración de WordPress | Gratis, con versión Pro de pago | Copias automáticas programadas de archivos y base de datos, con envío a destinos como Dropbox o S3. Pro añade más funciones. | 7.1.4 | 7.4 o superior | Sí | https://wordpress.org/plugins/backwpup/ |
| 5 | Mostrar la galería de trabajos y fotos antes/después | Modula Image Gallery – Photo Grid & Video Gallery | Gratis, con extensiones de pago | Galería de fotos en cuadrícula y soporte de video. Las extensiones avanzadas son de pago. | 7.0 | 5.6 o superior | Sí | https://wordpress.org/plugins/modula-best-grid-gallery/ |

## 2. Páginas de la fase 1 (5 pts)

**5 páginas**, 1 pt cada una. **Inicio** y **Contacto** son obligatorias; las otras 3 las eliges (no pueden ser del carro de compras).

| # | Página | Por qué la elijo (una línea) |
|---|---|---|
| 1 | Inicio (obligatoria) | Es la primera impresión de LashBeauty y desde ahí se llega a todo el sitio. |
| 2 | Contacto (obligatoria) | Es donde las clientas piden hora o consultan, con el formulario de Forminator. |
| 3 | Servicios | Muestra los tipos de pestañas y sus precios, que es lo primero que una clienta quiere saber. |
| 4 | Galería | Las fotos de trabajos antes/después son lo que más convence a una clienta, y usa Modula. |
| 5 | Sobre mí | Genera confianza en quien hace el servicio, algo clave en un tratamiento tan cercano. |

**Páginas que dejo para después:** tienda, carro de compras, pago, blog y preguntas frecuentes (fase posterior).

## 3. Plan del tema (5 pts)

**Nombre del tema:** lashbeauty-theme

**Custom o descargado:** Custom, porque así controlo el diseño de la marca. Si no resulta antes del miércoles 11 de noviembre, paso a un tema descargado (ver plan B).

**Carta Gantt (5 al 25 de noviembre):**

| Etapa | Inicio | Fin | Qué hago |
|---|---|---|---|
| Identidad visual | Jue 5 nov | Dom 8 nov | Paleta, tipografías y logo de LashBeauty |
| Home | Dom 8 nov | Mié 11 nov | Maquetar el Inicio con el tema propio |
| Páginas | Mié 11 nov | Lun 16 nov | Servicios, Galería, Sobre mí y Contacto |
| Plugins | Sáb 14 nov | Mar 17 nov | Instalar y configurar Yoast, Forminator, Akismet, BackWPup y Modula |
| **Checkpoint** | **Mié 18 nov** | **Mié 18 nov** | **Revisión y corrección de este documento** |
| Ajustes y pruebas | Mié 18 nov | Mar 24 nov | Probar formulario, velocidad, celular y SEO |
| **Entrega final** | **Mié 25 nov** | **Mié 25 nov** | **Sitio terminado y entregado** |

# Cronograma LashBeauty

Ejemplo con Mermaid (GitHub lo muestra como gráfico):

```mermaid
gantt
    title LashBeauty - 5 al 25 de noviembre
    dateFormat YYYY-MM-DD
    section Etapas
    Identidad visual          :2026-11-05, 4d
    Home                      :2026-11-08, 4d
    Paginas                   :2026-11-11, 6d
    Plugins                   :2026-11-14, 4d
    Ajustes y pruebas         :2026-11-18, 7d
    section Hitos
    Checkpoint (mie 18)       :milestone, 2026-11-18, 0d
    Entrega final (mie 25)    :milestone, 2026-11-25, 0d
```

## 4. Plan B (5 pts)

| Riesgo | Qué hago | Cuándo se activa (fecha o señal) |
|---|---|---|
| El tema propio no funciona o se rompe | Vuelvo al último commit de GitHub; si no resulta, paso a un tema descargado | Miércoles 11 de noviembre |
| Un plugin falla o no es compatible (por ejemplo, Forminator por la versión de PHP del hosting) | Uso la alternativa anotada: Contact Form 7 en lugar de Forminator, Antispam Bee en lugar de Akismet, galería nativa de WordPress en lugar de Modula | Al instalarlo y probarlo |
| El formulario de contacto con CSS personalizado pierde el diseño al navegar entre páginas o en incógnito | Entrego en la Fase A el formulario funcional con el estilo predeterminado de Forminator y dejo el CSS personalizado para la Fase B. Guardo una copia del CSS en un bloc de notas y en GitHub. En la Fase B investigo la causa: consola F12 (errores de carga de archivos de Forminator), carga por AJAX, módulos del plugin Rendimiento, caché y protección anti-bots de InfinityFree, y Cloudflare gratis como opción | Señal: el formulario aparece sin diseño tras recargar o navegar. Se entrega en la Fase A sin CSS personalizado y se retoma al iniciar la Fase B |
| InfinityFree da error 500 o 429 | Espero unos minutos y reintento; mientras, sigo trabajando en Local WP | Si dura más de 1 hora |
| El correo del formulario no llega a LashBeauty | Pruebo otra configuración de correo (FluentSMTP) y dejo un botón de WhatsApp como respaldo | Antes del 25 de noviembre |
| Akismet exige plan de pago para un sitio comercial | Lo reemplazo por Antispam Bee, que es gratis | Al configurarlo, antes del 17 de noviembre |

**Decisión:** Continúo con mi propuesta. Por ahora no hay cambios respecto de lo planteado: sigo con el tema propio lashbeauty-theme y con los 5 plugins elegidos (Yoast SEO, Forminator, Akismet, BackWPup y Modula). Si algo cambia, lo registro en la tabla de arriba.
