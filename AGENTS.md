# Instrucciones para agentes de IA

## Git: autoría y ramas (obligatorio)

Este repo es parte del portafolio de kaizenbnb. Los commits tienen que contar en su gráfico de GitHub.

Antes del primer commit de cada sesión:

```bash
git config user.name "kaizenbnb"
git config user.email "161928419+kaizenbnb@users.noreply.github.com"
```

- El autor de cada commit es siempre kaizenbnb con ese email. Nunca un email de agente o bot.
- Si el trabajo lo ha hecho un asistente de IA, añade el trailer al final del mensaje:
  `Co-authored-by: Claude <noreply@anthropic.com>` o `Co-authored-by: ChatGPT <noreply@openai.com>`.
- GitHub solo cuenta commits en la rama por defecto (`main`). Si trabajas en una rama, al terminar la tarea abre un PR y fusiónalo (merge o fast-forward, no squash con otro autor). No dejes ramas sin fusionar.
- Comprueba antes de hacer push: `git log -1 --format='%an <%ae>'` debe mostrar kaizenbnb.
