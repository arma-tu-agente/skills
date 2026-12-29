# Cómo instalar un skill

**Un skill es una hoja de instrucciones que tu agente guarda y usa solo cuando le toca.**

No necesitas programar. Hazlo desde un computador, en la app de Claude o en claude.ai.

## En la app de Claude

1. **Descarga** el archivo del skill que elegiste, por ejemplo `bandeja-de-entrada.zip`. No lo abras.
2. **Abre tus skills.** Entra a [tu lista de skills](https://claude.ai/customize/skills/yours). En la app de escritorio, haz clic en **Customize** y después en **Skills**. Si en vez de eso ves **Plugins**, entra ahí.
3. **Súbelo.** Haz clic en **Add** y después en **Upload skill**. Si no aparece, elige **Upload plugin**. Selecciona el .zip.
4. **Actívalo.** Busca el skill en tu lista y deja el interruptor encendido.
5. **Pruébalo.** Abre un chat nuevo y escribe: «Ayúdame con mi bandeja de entrada». La primera vez te guía, de a una pregunta.

El skill solo arma borradores y demos. Tú revisas y decides qué se manda.

### La primera vez con `bandeja-de-entrada`
La primera vez lo armamos juntos, con el Método Arma Tu Agente. Puedes parar y seguir otro día.

1. **Tu correo:** revisa si está conectado. Si no, te dice cómo conectarlo o partes pegando correos.
2. **Anota:** a qué te dedicas, quién te escribe, qué es urgente y qué no se toca.
3. **Relata:** cuentas cómo revisas tu correo, te propone categorías y tú las corriges. Te entrega tu hoja «Mis reglas de correo»: guárdala.
4. **Monta:** la prueba con 5 correos, comparando con lo que tú harías.
5. **Activa:** con un plan pagado y tu correo conectado, puede partir solo a la hora que elijas. Lee, ordena y deja los borradores escritos. Nada se envía sin que tú lo pidas. En el plan sin costo, lo abres tú cada día.

**¿Ya lo tenías instalado?** Sube el .zip nuevo y borra el anterior. Tus reglas van en tu hoja, no en el skill.

### Si algo no sale
- **No ves los skills o aparecen en gris:** en **Settings > Capabilities**, enciende **Code execution and file creation** (puede llamarse **Create and edit files**).
- **Tu Mac abrió el .zip y te quedó una carpeta:** clic derecho en la carpeta, **Comprimir**, y sube ese .zip.
- **Tu cuenta es de empresa y no te deja subir:** pídele a quien la administra que lo permita.
- **Claude no lo usa:** revisa que esté encendido y nómbralo: «Usa el skill bandeja-de-entrada».

## Si usas Claude Code

1. Descarga el .zip en tu carpeta Descargas.
2. Abre la terminal de tu Mac y pega esto (cambia el nombre si elegiste otro):

```
mkdir -p ~/.claude/skills && unzip -o ~/Downloads/bandeja-de-entrada.zip -d ~/.claude/skills
```

3. Abre Claude Code y pide lo mismo: «Ayúdame con mi bandeja de entrada». También puedes escribir `/bandeja-de-entrada`.

## Qué le puedes decir a cada uno

| Skill | Pega esto | Y escribe |
|---|---|---|
| `bandeja-de-entrada` | Nada si tu correo está conectado. Si no, tus correos, con quién los manda y la fecha | La primera vez, «Ayúdame con mi bandeja de entrada». Después, donde guardaste tu hoja, «Revisa mi correo» |
| `agenda-de-la-semana` | Tus pendientes. Si tu calendario no está conectado, también tus reuniones | La primera vez, «Ayúdame con mi agenda». Después, «Ordena mi semana» |
| `propuesta-comercial` | Las notas de tu reunión y tus precios | La primera vez, «Ayúdame con mis propuestas». Después, «Hazme una propuesta» o «Revisa las notas y ármame una demo de lo que pidió el cliente» |
| `acuerdos-de-reunion` (copiloto para reuniones) | Las notas o la transcripción de la reunión | La primera vez, «Ayúdame con mis reuniones». Después, «Prepárame la reunión con…» o «Hazme la minuta» |
| `proceso-escrito` | Nada, te va a entrevistar | «Quiero documentar cómo cotizamos» |

**Sobre la demo:** es una página para tocar y probar, marcada «Prototipo, datos de ejemplo». En la app de Claude se abre al lado del chat. En Claude Code queda un archivo `.html` en tu carpeta: ábrelo con doble clic. Para la demo no necesitas pegar precios. Ábrela y pruébala tú antes de mostrársela a tu cliente.

**Antes de pegar algo:** saca claves, datos bancarios y lo que sea confidencial.

---
Fuentes oficiales, revisadas el 29-dic-2026 (las pantallas pueden cambiar): [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Create custom skills](https://claude.com/docs/skills/how-to) · [Skills en Claude Code](https://code.claude.com/docs/en/skills) · [Gmail](https://claude.com/docs/connectors/google/gmail) · [Google Calendar](https://claude.com/docs/connectors/google/calendar) · [Tareas programadas](https://claude.com/docs/cowork/scheduled-tasks) · [Artifacts](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them). Los nombres de los botones están en inglés, como en esas páginas.
