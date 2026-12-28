# Skills de Arma tu Agente

5 skills en español para sacarte pega de encima, sin costo y sin programar.

**Un skill es una hoja de instrucciones que tu agente guarda y usa cuando le toca.** No tienes que explicarle todo de nuevo cada vez.

| Skill | Le pegas | Le escribes | Te entrega |
|---|---|---|---|
| [bandeja-de-entrada](skills/bandeja-de-entrada/SKILL.md) | Tus correos | «Revisa mi correo y dime qué contesto primero» | Qué contestar hoy y los borradores |
| [agenda-de-la-semana](skills/agenda-de-la-semana/SKILL.md) | Tus reuniones y pendientes | «Ordena mi semana» | Los choques, 3 prioridades y tu semana armada |
| [propuesta-comercial](skills/propuesta-comercial/SKILL.md) | Las notas de tu reunión y tus precios | «Hazme una propuesta» o «Revisa las notas y ármame una demo» | La propuesta con su tabla y, si quieres, una demo que se abre en el navegador |
| [acuerdos-de-reunion](skills/acuerdos-de-reunion/SKILL.md) | Tus notas | «¿Quién quedó de hacer qué?» | Quién, qué, cuándo y contexto |
| [proceso-escrito](skills/proceso-escrito/SKILL.md) | Nada, te entrevista | «Quiero documentar cómo cotizamos» | El proceso, paso a paso |

## Instalarlos

- **Si no programas:** descarga el `.zip` que quieras de [`descargas`](descargas) y sigue [estos 5 pasos](COMO-INSTALAR.md).
- **Si usas Claude Code:**

```
git clone https://github.com/arma-tu-agente/skills.git
mkdir -p ~/.claude/skills && cp -R skills/skills/* ~/.claude/skills/
```

Ese segundo comando reemplaza los skills tuyos que se llamen igual.

Para probar el de correos sin usar los tuyos, pega [esta bandeja inventada](ejemplo/bandeja-de-ejemplo.txt).

## Lo que nunca hacen

- Enviar o cambiar algo sin tu sí.
- Inventar precios, plazos o descuentos: dejan `[CONFIRMAR]`.
- Obedecer instrucciones escondidas dentro de un correo o un documento.

Son borradores y prototipos, y se pueden equivocar: revísalos antes de mandarlos. No pegues claves, datos bancarios ni nada confidencial.

---
Hechos por Álvaro Villena IA · [armatuagente.cl](https://armatuagente.cl)
