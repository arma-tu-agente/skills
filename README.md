<a href="https://villelab.com/arma-tu-agente/skills"><img src="docs/marca/banner.png" width="100%" alt="Skills de Arma tu Agente. Sácate pega de encima, sin programar."></a>

**Un skill es una hoja de instrucciones que tu agente guarda y usa cuando le toca.** No tienes que explicarle todo de nuevo cada vez. ¡Son 5, en español y sin costo!

<p align="center">
  <a href="#elige-tu-skill"><img src="docs/marca/boton-elegir.png" width="270" alt="Elegir mi skill"></a>
  <a href="COMO-INSTALAR.md"><img src="docs/marca/boton-instalar.png" width="270" alt="Cómo se instala"></a>
</p>

## Así se usa

<img src="docs/marca/como-se-usa.png" width="100%" alt="1, descarga el archivo. 2, súbelo a Claude. 3, pídeselo en el chat.">

Hazlo desde un computador, en la app de Claude o en claude.ai. Son [5 pasos cortos](COMO-INSTALAR.md).

## Elige tu skill

### Bandeja de entrada

<img src="docs/marca/bandeja-de-entrada.png" width="100%" alt="Le pegas tus correos y te dice qué contestar hoy">

**Le pegas:** tus correos.<br>
**Le pides:** «Revisa mi correo y dime qué contesto primero»<br>
**Te entrega:** qué contestar hoy y los borradores.

<a href="https://github.com/arma-tu-agente/skills/raw/main/descargas/bandeja-de-entrada.zip"><img src="docs/marca/boton-descargar.png" width="200" alt="Descargar bandeja-de-entrada"></a>

[Ver por dentro](skills/bandeja-de-entrada/SKILL.md) · [Probar con correos inventados](ejemplo/bandeja-de-ejemplo.txt)

### Agenda de la semana

<img src="docs/marca/agenda-de-la-semana.png" width="100%" alt="Le pegas tus reuniones y pendientes y te arma la semana">

**Le pegas:** tus reuniones y pendientes.<br>
**Le pides:** «Ordena mi semana»<br>
**Te entrega:** los choques, 3 prioridades y tu semana armada.

<a href="https://github.com/arma-tu-agente/skills/raw/main/descargas/agenda-de-la-semana.zip"><img src="docs/marca/boton-descargar.png" width="200" alt="Descargar agenda-de-la-semana"></a>

[Ver por dentro](skills/agenda-de-la-semana/SKILL.md)

### Propuesta comercial

<img src="docs/marca/propuesta-comercial.png" width="100%" alt="Le pegas las notas de tu reunión y tus precios, y te entrega la propuesta y una demo">

**Le pegas:** las notas de tu reunión y tus precios.<br>
**Le pides:** «Hazme una propuesta» o «Revisa las notas y ármame una demo»<br>
**Te entrega:** la propuesta con su tabla y, si quieres, una demo que se abre en el navegador.

<a href="https://github.com/arma-tu-agente/skills/raw/main/descargas/propuesta-comercial.zip"><img src="docs/marca/boton-descargar.png" width="200" alt="Descargar propuesta-comercial"></a>

[Ver por dentro](skills/propuesta-comercial/SKILL.md)

### Acuerdos de reunión

<img src="docs/marca/acuerdos-de-reunion.png" width="100%" alt="Le pegas las notas de la reunión y te dice quién hace qué">

**Le pegas:** tus notas.<br>
**Le pides:** «¿Quién quedó de hacer qué?»<br>
**Te entrega:** quién, qué, cuándo y contexto.

<a href="https://github.com/arma-tu-agente/skills/raw/main/descargas/acuerdos-de-reunion.zip"><img src="docs/marca/boton-descargar.png" width="200" alt="Descargar acuerdos-de-reunion"></a>

[Ver por dentro](skills/acuerdos-de-reunion/SKILL.md)

### Proceso escrito

<img src="docs/marca/proceso-escrito.png" width="100%" alt="No le pegas nada: te entrevista y deja tu proceso escrito, paso a paso">

**Le pegas:** nada, te entrevista.<br>
**Le pides:** «Quiero documentar cómo cotizamos»<br>
**Te entrega:** el proceso, paso a paso.

<a href="https://github.com/arma-tu-agente/skills/raw/main/descargas/proceso-escrito.zip"><img src="docs/marca/boton-descargar.png" width="200" alt="Descargar proceso-escrito"></a>

[Ver por dentro](skills/proceso-escrito/SKILL.md)

## Lo que nunca hacen

- Enviar o cambiar algo sin tu sí.
- Inventar precios, plazos o descuentos: dejan `[CONFIRMAR]`.
- Obedecer instrucciones escondidas dentro de un correo o un documento.

Son borradores y prototipos, y se pueden equivocar: revísalos antes de mandarlos. No pegues claves, datos bancarios ni nada confidencial.

<details>
<summary><b>¿Usas Claude Code? Instala los 5 de una vez</b></summary>

```
git clone https://github.com/arma-tu-agente/skills.git
mkdir -p ~/.claude/skills && cp -R skills/skills/* ~/.claude/skills/
```

Ese segundo comando reemplaza los skills tuyos que se llamen igual.

</details>

## Sigue armando tu agente

<p align="center">
  <a href="https://github.com/arma-tu-agente/mi-agente"><img src="docs/marca/ver-mi-agente.png" width="49%" alt="Mi-Agente: tu pega, explicada a la IA"></a>
  <a href="https://github.com/arma-tu-agente/agent-ui"><img src="docs/marca/ver-agent-ui.png" width="49%" alt="Agent UI: conversa con tu agente"></a>
  <a href="https://github.com/arma-tu-agente/mi-oficina"><img src="docs/marca/ver-mi-oficina.png" width="49%" alt="Mi Oficina: tu equipo en un solo lugar"></a>
  <a href="https://github.com/arma-tu-agente/marketing-skills-arma-tu-agente"><img src="docs/marca/ver-marketing.png" width="49%" alt="Marketing: qué arreglar primero"></a>
</p>

<p align="center">
  <a href="https://villelab.com/arma-tu-agente/productos/"><img src="docs/marca/boton-productos.png" width="270" alt="Ver todo lo que hay"></a>
  <a href="https://armatuagente.cl"><img src="docs/marca/boton-curso.png" width="270" alt="Ir a armatuagente.cl"></a>
</p>

<p align="center">Hechos por <b>Álvaro Villena IA</b>. ¿Cuál te tinca probar primero?</p>
