# gazetteprowebinars

Portal público de **GazettePro Webinars**, publicado en `https://abaxgrid.com/gazetteprowebinars/`.
Usa el mismo estilo visual que `abaxgrid.com/gazettepro/` (Source Serif 4, IBM Plex, azul registro).

```
index.html                      → índice de la serie
assets/gp-webinars.css          → estilos compartidos
assets/og-webinars.jpg          → vista previa del índice
agenda-tributaria-2027/         → webinar del 14 de diciembre de 2026
  index.html
  invitacion-cuadrada.jpg       → tarjeta para chats y grupos
  invitacion-estado.jpg         → tarjeta para Estados e historias
  og.jpg                        → vista previa al compartir el enlace (1200×630)
  ponente.jpg
_snippets/                      → fragmentos para pegar en el repo gazettepro (no se publican)
```

## Nueva sesión
1. Copiar `agenda-tributaria-2027/` con el nombre de la sesión.
2. Cambiar textos, enlace de Tally e imágenes.
3. Actualizar las URL absolutas: `canonical`, `og:url`, `og:image`, `twitter:image` y `PAGE` en el script.
4. Agregar la tarjeta en `index.html`.

## Probar la vista previa
Pegar el enlace en un chat de WhatsApp consigo mismo, o revisarlo en el Post Inspector de LinkedIn.
