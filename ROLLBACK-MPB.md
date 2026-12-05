# Cómo sale mpb hoy y cómo volver atrás

Fecha de este escrito: 5-dic-2026 (America/Mexico_City). Nada de esto está desplegado otra vez: solo documenta lo que ya está en vivo y deja un respaldo en la rama.

## Lo que se ve hoy en https://mpb.jorgesuarez.com.mx/

No es `main`. `main` (`a90863bd7122c98c6ea7f761170d5df9ea2b5dda`) ya trae brandkit 0.3 y juice 1.0.1. Lo de hoy no: no hay `/brand/`, ni juice, ni papacito-shell; las letras salen de Google Fonts (Inter). Por eso **desplegar main no es volver atrás**: sería subir el brandkit encima de lo que la gente ve ahora.

Lo de hoy coincide, archivo por archivo (css, js, imágenes e `index.html` de origen), con el commit `5268092c5204e6b168b5cc25d4aeb1dca4020ba5` del 29-ene-2026 («fix: Acceso VIP now captures email + all buttons lead to wizard»). Ese commit es anterior al brandkit (octubre) y anterior a la rama `moona/sistema-unico-mpb`.

El HTML que llega al navegador es ese `index.html` más dos inyecciones en el borde, que no viven en el repo:

1. `pulso-inyector` (ruta de Worker `mpb.jorgesuarez.com.mx/*`), que pega el script de pulso.jorgesuarez.com.mx.
2. A veces el faro de analítica de Cloudflare (`data-cf-beacon`).

La ruta `mpb.jorgesuarez.com.mx/js/*` está sin script a propósito, para que los módulos JS no se rompan con HTML inyectado.

Copia de este corte: carpeta `respaldo-vivo-2026-12-05/` en esta misma rama. `index.html` es el del commit (el que se redeploya). `index.vivo.html` es la respuesta cruda del 5-dic, solo como evidencia.

## Cómo se publica hoy

- **Plataforma:** Worker de Cloudflare, no Pages ni Vercel ni GitHub Pages.
- **Nombre del Worker:** `master-prompt-builder`
- **Cuenta:** la de jorgefsb@gmail.com (Cloudflare account `99bb5d85ed8aca01c33a59ff82afa44a`).
- **Dominio:** `mpb.jorgesuarez.com.mx` enganchado al Worker (Workers Custom Domain, DNS AAAA `100::` naranja, registro de solo lectura). Zona `jorgesuarez.com.mx`.
- **Último deploy de ese Worker:** 22-ago-2026, 17:15 America/Mexico_City, con Wrangler, mensaje «Secure MPB deployment; disable preview URLs». Versión `256b907d-dad3-4640-98b3-d8a5b84d3764`. Previews apagadas.
- **Encima del Worker:** la ruta `mpb.jorgesuarez.com.mx/*` pasa por `pulso-inyector`. No hay que tocarla para volver atrás.

No es Cloudflare Pages (no hay proyecto de Pages para mpb). GitHub Pages está apagado (`has_pages: false`; `jorgefsb.github.io/master-prompt-builder` da 404). Hubo un build de Pages el 15-feb-2026 desde el commit `2af98f2` (solo agregó el CNAME); no es lo que se sirve hoy. El proyecto de Vercel `master-prompt-builder.vercel.app` existe pero está desactivado (`DEPLOYMENT_DISABLED`).

Hay otro Worker, `every-jorgesuarez-mpb`, y el host `mpb.apps.jorgesuarez.com.mx` (va a `every-app-gateway`). Eso no es el sitio público.

## Cómo volver atrás (después de subir la barra común)

1. No despliegues `main`. No toques DNS. No quites `pulso-inyector`.
2. Sube al Worker `master-prompt-builder` la carpeta `respaldo-vivo-2026-12-05/` de esta rama, **sin** `index.vivo.html` ni `MANIFIESTO.json`. Con Wrangler, desde una máquina con sesión de Cloudflare, algo así: apuntar el directorio de estáticos a esa carpeta (o a un checkout del commit `5268092`) y `wrangler deploy` al Worker `master-prompt-builder`, con previews apagadas como hoy.
3. Si el deploy de la barra común quedó como una versión nueva del mismo Worker, también sirve `wrangler rollback` a la versión anterior (`256b907d-dad3-4640-98b3-d8a5b84d3764` era la de producción el 5-dic-2026, antes de cualquier subida de la barra).
4. Comprueba que https://mpb.jorgesuarez.com.mx/ vuelve a cargar Google Fonts Inter, que `/brand/0.3/tokens.css` sigue en 404, y que el HTML de origen coincide con `5268092` (el pulso puede seguir inyectado).
5. El brandkit que sí está en `main` y en esta rama no se pierde: vive en git. Solo no está en el Worker de hoy.

## Cómo no volver atrás

- Desplegar `main` o esta rama `moona/sistema-unico-mpb` pensando que eso restaura lo de hoy: no. Esas ramas ya tienen brandkit y, en esta, la barra común.
- Apagar `pulso-inyector` o borrar el dominio del Worker.
- Publicar `index.vivo.html` tal cual (lleva scripts del borde).
