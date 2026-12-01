# IPTV Colombia

Playlists M3U con canales de television de Colombia, organizadas por tipo.

## Archivos

- colombia_tv_abierta.m3u - Canales de television abierta (TDT): Caracol, RCN, Canal 1, Senal Colombia, Canal Institucional, Citytv, Canal Capital, Trece, Teleantioquia, Telepacifico, Telecaribe, Telecafe, Telemedellin, Teleislas, Canal TRO, Zoom, etc. (23 canales)
- colombia_tv_paga.m3u - Canales de television paga/premium: Star Channel, Win Sports, Win+ Futbol, Caracol Internacional, RCN Novelas, RCN Mas, Red+, Claro Musica TV, Noticias RCN, NTN24, Cablenoticias, TeleNostalgia. (12 canales)
- colombia_completo.m3u - Todos los canales colombianos disponibles en el indice de iptv-org. (129 canales)

## Uso

Pega la URL "raw" del archivo en tu reproductor IPTV (VLC, Kodi, TiviMate, IPTV Smarters, Stremio addon, etc.).

Ejemplo (rama main):
https://raw.githubusercontent.com/kimmichlahn-hub/iptv-colombia/main/colombia_tv_abierta.m3u

## EPG (guia de programacion)

Las playlists incluyen x-tvg-url apuntando a un EPG de Colombia:
https://www.free-epg.de/api/epg/co.xml.gz

## Fuente

Los streams provienen del proyecto publico iptv-org/iptv (https://github.com/iptv-org/iptv). Esta lista solo reorganiza enlaces ya publicos; no aloja video. Algunos streams pueden estar geo-bloqueados o dejar de funcionar.

## Licencia

CC0 / Unlicense (igual que la fuente).


## Lista verificada (recomendada)

colombia_verificado.m3u contiene solo los canales cuyo stream respondio HTTP 200/206 en la verificacion (88 canales). Es la lista mas estable para evitar canales que se quedan cargando.

Los canales que devolvieron 403 (bloqueo geografico) pueden funcionar desde Colombia aunque no se verificaron desde esta ubicacion; se excluyeron de la lista verificada para evitar bloqueos. Canales con 404/timeout se excluyeron por estar caidos.

## Verificacion

Streams probados con curl (User-Agent de navegador, timeout 10s, redirects seguidos). Fecha: 2026-12-01.
