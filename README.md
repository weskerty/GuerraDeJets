# Guerra de Jets

Aviones F-16 en 3D sobre Asuncion, para jugar online con hasta 8 personas o contra bots: metralla, misiles guiados, alas que se rompen y chat de voz. En el navegador, sin instalar nada.

Jugar: https://git.cheagana.com/GuerraDeJets/

- Salas, voz, perfil, amigos e invitaciones: [P2P](https://github.com/weskerty/P2P), se carga de `../P2P/1/p2p.js` del mismo dominio.
- Mandos, carga, anuncios y 3D: `web/js/lib/Juego.js` de [cheagana.com](https://github.com/CheAgana/MyNiEcomerce).
- Sin compilar: cada cambio en `main` publica la web.

Probar: clonar P2P al lado de este repo, `python3 -m http.server` en la carpeta que los contiene y abrir `/GuerraDeJets/`.

## Licencia

Codigo: [FSS](LICENSE.md). Los modelos, mapas y sonidos mantienen la licencia de su autor: [LICENCIAS.txt](LICENCIAS.txt).

## Menciones

- F-16 de [Carlos.Maciel](https://sketchfab.com/3d-models/f16-c-falcon-4bc2ff75dc584af2afd0aa6bd8b79015), CC BY 4.0, con cambios.
- Mapa de colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) y edificios de Microsoft, ODbL.
- Cielo de [Sierra Water](https://patch.gg/rehan/sierra-water), por Rehan, MIT.
- Relieve: Terrain Tiles de [Mapzen](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).
- Aviso de suelo: [TheDeve](https://www.youtube.com/watch?v=z4e1U_qjNt4). Sonido al caer: [The flying Mylle](https://www.youtube.com/watch?v=BIXuFDndKko). Sin licencia indicada.
- [Three.js](https://threejs.org/), MIT.
