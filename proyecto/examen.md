
# Examen: Construyo el home de mi sitio

## Mi sitio
- **URL en producción:** https://proyectolashbeauty.infinityfree.me
- **Tema:** Neve 4.2.20 (camino 1: tema de WordPress)
- **Repo:** https://github.com/trini1234/mi_emprendimiento_wp

## Pantallazos

### Sitio en producción
![Home en producción](home-produccion.png)

### Sitio en Local
No pude dejar mi sitio completo corriendo en Local. Instalé el programa
Local y creé el sitio `lashbeauty`, que abre en `lashbeauty.local` y
muestra un WordPress vacío con el tema por defecto. Sin embargo, los
botones "WP Admin" y "Open site" de Local no abrían nada, así que no
pude entrar al panel para instalar Neve ni traer mi home.

![Sitio en Local](home-local.png)

## Lighthouse (producción, modo móvil)

| Categoría | Puntaje |
|---|---|
| Rendimiento | 94 |
| Accesibilidad | 100 |
| Buenas prácticas | 100 |
| SEO | 100 |

![Lighthouse](lighthouse-produccion.png)

Nota: InfinityFree redirige la URL a `/?i=1`; no afecta la medición.

## Respaldo
Intenté hacer la copia con BackWPup, pero no inició en el hosting
gratuito (el aviso de WP-Cron indicaba que las tareas automáticas no
corren). Probé también el respaldo de Softaculous, que no mostró la
opción, y finalmente exporté la base de datos con phpMyAdmin:
[ver respaldo](if0_43238252_wp796.sql.zip).
