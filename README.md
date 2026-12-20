# MesaManía Ultimate 6 - actualización funcional

## Qué cambia
- Contador en directo de conexiones Socket.IO, salas y partidas activas. Las conexiones no equivalen necesariamente a personas únicas.
- Reglas por apartados numerados y con iconos.
- Avisos destacados de eventos económicos, agua, tocado, hundido, victoria y bancarrota.
- Jugadores en bancarrota identificados como espectadores de Ciudad Capital, sin derecho a realizar acciones.
- La selección de color no vuelve a aparecer tras terminar la partida.

## Límites
El modo espectador es parcial: no permite incorporarse a una sala ya iniciada ni reconectarse automáticamente. Las partidas siguen en memoria. Las reglas de Parchís y Ciudad Capital siguen simplificadas. No sustituye todavía una versión final sometida a pruebas multijugador exhaustivas.

## Sustituir en GitHub
En `mesamania-ultimate-2`, sustituye los archivos `server.js`, `package.json`, `package-lock.json`, `public/index.html`, `public/app.js` y `public/style.css`. Conserva `public/assets/` con las imágenes existentes. No borres primero la versión actual; conserva copia y despliega después de probar.

Para ejecutar: `npm ci`, `npm start` con Node.js 20+. Pruebas: `npm test`.

Imágenes de tablero, barco y fondo generadas con Microsoft Copilot.
