# Lorina — Community Edition

Asistente inteligente para **una comunidad Discord**: moderación, soporte, base de conocimiento y herramientas de staff.

---

## Despliegue

```bash
pip install -r requirements.txt
copy .env.example .env
# Editar DISCORD_TOKEN, GUILD_ID, roles y canales
cd bot
python main.py
```

---

## Comandos

### Comunidad
- `@Lorina <pregunta>` — respuestas con FAQ/conocimiento
- `/help` · `/profile` · `/knowledge search`
- `/support faq` · `/support ticket`

### Staff
- `/staff summary|incidents|report|activity|review`

### Moderación
- `/warn` `/mute` `/kick` `/ban`
- `/history` `/reputation` `/modstats`

### Admin
- `/knowledge add|edit|remove`
- `/support faq_add`
- `/personality` `/behavior`

---

## Arquitectura

```
Discord → cogs/ → LorinaBot → [Moderation | Knowledge | Support | Staff]
                                    ↓ EventManager
                                    ↓ SQLite (bot/data/hatta.db)
```

---

## Mantenimiento

- **BD:** `bot/data/hatta.db`
- **Logs:** `bot/logs/hatta.log` (rotación automática)
- **Migraciones:** `database/migrations/versions/` (001 → 003)

---

MIT License
