# Race Track & Street Props Low Poly 3D: 166 modelos 3D low poly rompibles de pista de carreras, borde de carretera y calle (glTF/GLB, CC0)

🇬🇧 [English](README.md) · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 **Español**

![Mosaico con los 166 props low poly del paquete](docs/all-props.jpg)

**[Descarga gratuita](https://kkyqr.itch.io/race-track-street-props-low-poly-3d)** (donación opcional) · **[Video en YouTube](https://www.youtube.com/watch?v=5mKvgGSDqMs)**

**Race Track & Street Props Low Poly 3D** es un paquete gratuito de **166 objetos de escenario en 3D low poly** para juegos de carreras y de conducción, con el aspecto retro de las consolas de 64 bits: borde de tramo de rally y de pista, salida y llegada, parque de asistencia, concesionario, calle de ciudad y pueblo del interior. **85 se rompen**: el mismo archivo trae el objeto entero y las piezas prefracturadas. 156 vienen de un juego de rally en desarrollo y 10 se hicieron solo para este paquete; todo es genérico, sin marcas reales.

## Qué incluye

- **Carrera y borde de carretera (95):** conos, fardos de heno, pilas de neumáticos, señales de curva, vallas, guardarraíles, barreras, bidones, cajas, palés, arbustos, troncos, rocas, banderas, torre de iluminación y postes de telégrafo; y para la salida y la llegada: rampa de salto, podio de tres escalones, arco inflable, mesa de cronometraje con sombrilla, manga de viento y altavoz en trípode.
- **Parque de asistencia (26):** caja y carro de herramientas, gato hidráulico, caballete, compresor, generador, sillas, mesa plegable, bidón de agua, garrafa de combustible, nevera portátil, ruedas, parachoques y capó de repuesto, carpa plegable, extintor, cubo, banco de trabajo, estantería, manguera, bandera vela y rack de neumáticos.
- **Concesionario (17):** macetas, palmera en maceta, sofá, sillón, mesa de centro de vidrio, mostrador de recepción, tótem, expositores de ruedas y neumáticos, silla de oficina, escritorio de vendedor, taburete, lámpara de pie, mampara de vidrio, plataforma giratoria y poste con cordón.
- **Ciudad y pueblo (28):** banco, farola, papeleras, hidrante, quiosco de revistas, señales de tráfico sin texto, semáforo, bolardo, jardinera, buzón, parada de autobús, aparcabicis, valla de obra, cabina telefónica, carrito de compras, parquímetro, caja de frutas, barril, caja de botellas, panel de vidrio, maceta de cerámica, carrito de palomitas, pozo con torno, carreta de bueyes y tendedero con ropa.

## Datos técnicos

- glTF 2.0 binario (.glb), de 6,0 a 144,7 KB; 20 a 1408 triángulos (234 de media).
- Color por vértice multiplicado por una textura gris de 64 × 64 px por material.
- Objeto `Whole` (el prop montado) y, en los 85 rompibles, de 2 a 7 piezas `Piece_00`, `Piece_01`...
- [`catalog.json`](catalog.json) con masa, colisionador simple y resistencia al impacto de cada prop y de cada pieza, en inglés y portugués.
- Metros, Y hacia arriba, frente hacia +Z. Funciona en cualquier motor de juego, biblioteca 3D web o editor 3D que lea glTF 2.0.

## Preguntas frecuentes

### ¿Puedo usarlo en un juego comercial?

Sí. El paquete es CC0 1.0: úsalo, modifícalo y redistribúyelo sin pedir permiso ni dar crédito.

### ¿Cómo se rompen los props?

Cada prop rompible trae el objeto entero y de 2 a 7 piezas en su sitio; cuando el impacto supera la resistencia del catálogo (`impact_resistance_ns`), cambia el entero por las piezas y crea un cuerpo físico para cada una.

### ¿Qué programas abren los archivos?

Cualquier editor 3D, motor de juego o biblioteca 3D web que lea glTF 2.0 binario (.glb). Activa el color por vértice en el material si los colores se ven grises.

### Usé una versión anterior del paquete. ¿Qué cambió?

Desde diciembre de 2026 el paquete tiene un nombre nuevo y todo está en inglés: carpetas, nombres de archivo, campos del catálogo y objetos de los .glb. Los modelos son los mismos, y cada prop del catálogo guarda su id anterior en `former_id`.

## Licencia

Dominio público, [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/): puedes usar, modificar y redistribuir los modelos, también en juegos comerciales, sin pedir permiso ni dar crédito. El crédito a Kayque Rotondo es bienvenido.

La documentación completa está en inglés ([README.md](README.md)) y en portugués ([README.pt-BR.md](README.pt-BR.md)).
