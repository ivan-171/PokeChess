# PokéChess — edición visual 1.1

Rediseño de la página principal de la expedición de cinco regiones. Carbón y albaricoque, tipografía de juego legible, tienda en una tira de selección sin tarjetas ornamentales, contadores y sinergias claras. La reserva queda inmediatamente bajo el tablero en móvil, de forma que se arrastra sin recorrer las sinergias. Ajustado el ancho real del tablero horizontal. Conservados arte, sprites, música existente y código del juego, incluida la clave pokemon-auto-chess-v3. La edición alternativa Play.html permanece intacta.

## Verificación

- Chromium con WebGL de software: 320×568, 393×852, 844×390, 1280×900. Inicio, primera formación, guía, detalle de rasgo y ficha de oferta; 20 escenas, sin errores JS ni desplazamiento horizontal del documento. El carrusel de tienda conserva desplazamiento interno.
- A 393×852 la compra real de Charmander costó 2 (7→5), la reserva recibió al cuarto Pokémon; el arrastre intercambió su posición con el Pokémon del campo y la formación se mantuvo al recargar. Se probó fijar/desfijar tienda, exportación JSON, combate real a velocidad 3× (victoria, ronda 2) y recarga offline con ronda/victorias intactas.
- Comparación textual de los tres scripts embebidos: sin cambios en simulador, acciones, arte empaquetado ni formato de guardado. No hay suite unitaria en el repositorio compilado. No se ha probado un iPhone físico ni se ha completado la campaña entera.
