# La demo

Una página interactiva que se abre en el navegador. Sirve para que el cliente diga «eso es» o «no, así no». No es el producto.

## Elige qué mostrar
Muestra lo principal que pidió el cliente, en 2 o 3 pantallas, con **un recorrido que funcione de principio a fin**: la persona elige o llena algo, aprieta un botón y ve un resultado que cambia según lo que hizo. Solo lo que está en las notas; no agregues funciones, ni siquiera como «próximamente».

## Reglas de la demo
- **Marcada siempre.** La franja «Prototipo, datos de ejemplo» queda visible en todas las pantallas.
- **Nada del cliente.** Sin su nombre, logo, colores, personas, cargos, contactos, direcciones ni cifras propias. Escribe «tu empresa». Los nombres y datos de ejemplo son inventados y genéricos («Equipo 1», «Persona A»), y no se parecen a los de las notas.
- **Sin promesas.** Nada de precios, plazos, garantías, porcentajes de mejora, certificaciones ni «incluye».
- **Que no parezca real lo que no lo es.** Si pidió conectar otro sistema, enviar avisos o generar un documento oficial, no lo simules como hecho: va en «Lo que falta por definir». Un botón que en la vida real mandaría algo dice «Ver ejemplo», y su resultado también se llama ejemplo.
- **Contenido de muestra: poco, simple y a la vista que es de ejemplo.** Para que la demo se entienda, escribe textos cortos de conocimiento general (una pregunta como «¿Qué parte guarda la energía?», un punto como «Limpieza por fuera»). No llenes la pantalla de «por definir».
- **Seguridad, normas, procedimientos, medidas límite y temas legales: no los inventes.** Ahí va «[Contenido por definir con un especialista]», una sola vez por pantalla. Tampoco inventes duraciones ni puntajes como si fueran acuerdos: di «en este ejemplo».
- **Lo que falta, a la vista.** Lista de 3 a 6 puntos abiertos, siempre visible: lo que quedó sin decidir, lo que pidió y la demo no hace, y lo que depende de otros. En palabras que el cliente pueda leer: nada de precios, descuentos ni comentarios internos de las notas.

## Cómo se hace
1. Parte de la plantilla `assets/demo-base.html` de este skill (en Claude Code, `${CLAUDE_SKILL_DIR}/assets/demo-base.html`). Trae el diseño, la franja, las pantallas y la lista de pendientes. Si no la puedes leer, haz la página tú con estas mismas reglas.
2. Reemplaza todo lo que está entre [corchetes], menos «[Contenido por definir…]». Cambia las pantallas y agrega la lógica al final del script. Puedes cambiar `--color` por otro que se lea bien con texto blanco.
3. Un solo archivo: estilos y código adentro. Sin internet: nada de imágenes, letras, librerías ni enlaces externos, y ningún formulario que mande datos.
4. Pensada primero para el teléfono: sin desbordar a lo ancho, botones grandes, textos cortos. En español de Chile, de tú.
5. **En la app de Claude:** créala como artifact. **En Claude Code:** guárdala como `demo-[tema].html` en la carpeta actual, sin el nombre del cliente ni reemplazar un archivo que ya exista, y no la publiques.

## Antes de entregarla, revisa
Sigue el recorrido leyendo tu código: cada botón hace algo, cada `id` que usa el código existe, y la primera pantalla no está vacía. Busca en el archivo el nombre del cliente y de las personas de las notas: no debe aparecer ninguno.

## Qué dices en el chat
- **La demo:** dónde quedó y cómo abrirla (en Claude Code: doble clic en el archivo).
- **Pruébala así:** el recorrido, en 3 pasos o menos.
- **Dejé fuera:** lo que pidió el cliente y la demo no hace.
- **Me falta saber:** máximo 3 preguntas.

No digas que la probaste en un navegador si no lo hiciste. Cierra con esta línea: **Es un prototipo con datos de ejemplo. No lo compartí con nadie. Dime qué cambio.** Si aún no hay propuesta, agrega: **¿Armo también la propuesta?**
