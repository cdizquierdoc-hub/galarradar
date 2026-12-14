# GalarRadar · TikTok de Galarmobil

Monitor de lives y contenido de TikTok de los asesores de Galarmobil y de la competencia (Jetour, Chery, Changan, Autolasa, GAC y otros). Basado en el motor de SAPO.

**Dashboard:** https://cdizquierdoc-hub.github.io/galarradar/
**Encuesta para asesores:** https://cdizquierdoc-hub.github.io/galarradar/encuesta/

## Cómo funciona
- GitHub Actions revisa cada minuto si cada cuenta está en LIVE (`monitor.py`) y guarda inicio, fin y duración en la rama `data`.
- Cada hora recoge seguidores, videos, vistas, likes, comentarios, compartidos y engagement (`social.py`).
- El dashboard (`index.html`, GitHub Pages) lee esos datos: Lives, Nosotros vs Competencia, Contenido y Encuesta.

## Cuentas
`vendedores/galarmobil.csv` (asesores y cuenta oficial) y `vendedores/competencia.csv`. Formato: `usuario,agencia,nombre,activo,tipo,rol,plataforma`.
Locales de Galarmobil: GALARMOBIL AMERICAS, GALARMOBIL LA AURORA, GALARMOBIL SUR (confirmar). Pon `NO` en `activo` para dejar de monitorear una cuenta.
