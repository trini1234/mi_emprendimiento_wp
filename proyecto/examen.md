
# Examen: Construyo el home de mi sitio

## Mi sitio
- **URL en producción:** https://proyectolashbeauty.infinityfree.me
- **Tema:** Neve 4.2.20 (camino 1: tema de WordPress)
- **Repo:** https://github.com/trini1234/mi_emprendimiento_wp

## Pantallazos

### Sitio en producción
Nota: en este pantallazo de tamaño completo no se ven dos imágenes: la
del círculo "Lifting" (sección "Elige tu servicio") y la de la tarjeta
"Lifting" (sección "Nuestros servicios"). Las imágenes del sitio se
cargan de forma diferida (lazy load) y la herramienta de captura de
tamaño completo de Chrome no logra esperarlas, aunque lo intenté más de
una vez. En el sitio real sí se muestran, como se puede comprobar al
abrir la URL de producción.

![Home en producción](capturas/home-produccion.png)

### Sitio en Local
No pude dejar mi sitio completo corriendo en Local. Instalé el programa
Local y creé el sitio `lashbeauty`, que abre en `lashbeauty.local` y
muestra un WordPress vacío con el tema por defecto. Sin embargo, los
botones "WP Admin" y "Open site" de Local no abrían nada, así que no
pude entrar al panel para instalar Neve ni traer mi home.

![Sitio en Local](capturas/home-local.png)

## Lighthouse (producción, modo móvil)

| Categoría | Puntaje |
|---|---|
| Rendimiento | 94 |
| Accesibilidad | 100 |
| Buenas prácticas | 100 |
| SEO | 100 |

![Lighthouse](capturas/lighthouse-produccion.png)

Nota: InfinityFree redirige la URL a `/?i=1`; no afecta la medición.

## Respaldo
Intenté hacer la copia con BackWPup, pero no inició en el hosting
gratuito (el aviso de WP-Cron indicaba que las tareas automáticas no
corren). Probé también el respaldo de Softaculous, que no mostró la
opción, y finalmente exporté la base de datos con phpMyAdmin:
[ver respaldo](if0_43238252_wp796.sql.zip).

## Reflexión

Lo que más me costó fue acomodar bien los textos de las páginas, porque
al principio se veían desordenados y muy pequeños. Con ayuda de la IA
logré que se leyeran bien, también en el celular.
Lo que más me gustó construir fue el home, porque pude elegir los colores
y las imágenes que más me representaban: el rosado suave del hero, las
fotos de mega volumen, efecto anime y lifting, y la galería de resultados.
La IA me ayudó en la mayoría del proceso. Por ejemplo, con Lighthouse y
con la optimización de las imágenes, y con ordenar el home en secciones
parecidas a mi prototipo de Stitch.
A veces me confundió con los nombres de herramientas y sitios.
Entiendo bien cómo armar el home con bloques de WordPress y cómo crear
menús y páginas. Lo que la IA me resolvió sin que lo entendiera del todo
fueron los problemas técnicos del hosting, como el respaldo: BackWPup no
inició por el WP-Cron y terminé exportando la base de datos con phpMyAdmin.
Si empezara hoy, lo haría más profesional y con más detalles, y probaría
Local desde el principio para no quedarme sin esa parte.
Me gustó lo que creé y me gustaría continuar con este sitio en la etapa 2,
haciéndolo más personalizado, con mi propio estilo y mis fotos de trabajos.
