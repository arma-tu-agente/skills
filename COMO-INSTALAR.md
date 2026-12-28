# Cómo instalar un skill

**Un skill es una hoja de instrucciones que tu agente guarda y usa solo cuando le toca, para que no tengas que explicarle todo de nuevo.**

No necesitas programar. Hazlo desde un computador, en la app de Claude o en claude.ai.

## En la app de Claude

1. **Descarga** el archivo del skill que elegiste, por ejemplo `bandeja-de-entrada.zip`. No lo abras.
2. **Abre tus skills.** Entra a [tu lista de skills](https://claude.ai/customize/skills/yours). En la app de escritorio, haz clic en **Customize** y después en **Skills**. Si en vez de eso ves **Plugins**, entra ahí.
3. **Súbelo.** Haz clic en **Add** y después en **Upload skill**. Si no aparece, elige **Upload plugin**. Selecciona el .zip.
4. **Actívalo.** Busca el skill en tu lista y deja el interruptor encendido.
5. **Pruébalo.** Abre un chat nuevo, pega algunos correos y escribe: «Revisa mi correo y dime qué contesto primero».

El skill solo arma borradores y demos. Tú revisas y decides qué se manda.

### Si algo no sale
- **No ves los skills o aparecen en gris:** en **Settings > Capabilities**, enciende **Code execution and file creation** (puede llamarse **Create and edit files**).
- **Tu Mac abrió el .zip y te quedó una carpeta:** clic derecho en la carpeta, **Comprimir**, y sube ese .zip.
- **Tu cuenta es de empresa y no te deja subir:** pídele a quien la administra que lo permita.
- **Claude no lo usa:** revisa que esté encendido y nómbralo: «Usa el skill bandeja-de-entrada».

## Si usas Claude Code

1. Descarga el .zip en tu carpeta Descargas.
2. Abre la terminal de tu Mac y pega esto (cambia el nombre si elegiste otro):

```
mkdir -p ~/.claude/skills && unzip ~/Downloads/bandeja-de-entrada.zip -d ~/.claude/skills
```

3. Abre Claude Code y pide lo mismo: «Revisa mi correo y dime qué contesto primero». También puedes escribir `/bandeja-de-entrada`.

## Qué le puedes decir a cada uno

| Skill | Pega esto | Y escribe |
|---|---|---|
| `bandeja-de-entrada` | Tus correos, con quién los manda y la fecha | «Revisa mi correo y dime qué contesto primero» |
| `agenda-de-la-semana` | Tus reuniones y pendientes | «Ordena mi semana» |
| `propuesta-comercial` | Las notas de tu reunión y tus precios | «Hazme una propuesta» o «Revisa las notas y ármame una demo de lo que pidió el cliente» |
| `acuerdos-de-reunion` | Las notas de la reunión | «¿Quién quedó de hacer qué?» |
| `proceso-escrito` | Nada, te va a entrevistar | «Quiero documentar cómo cotizamos» |

**Sobre la demo:** es una página para tocar y probar, marcada «Prototipo, datos de ejemplo». En la app de Claude se abre al lado del chat. En Claude Code queda un archivo `.html` en tu carpeta: ábrelo con doble clic. Para la demo no necesitas pegar precios. Ábrela y pruébala tú antes de mostrársela a tu cliente.

**Antes de pegar algo:** saca claves, datos bancarios y lo que sea confidencial.

---
Fuentes oficiales, revisadas el 28-dic-2026 (las pantallas pueden cambiar): [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Create custom skills](https://claude.com/docs/skills/how-to) · [Skills en Claude Code](https://code.claude.com/docs/en/skills) · [Artifacts](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them). Los nombres de los botones están en inglés, como en esas páginas.
