# ¿Me llega para gambas?

Una pregunta. Una respuesta. Probablemente, no.

**Web:** https://mellegaparagambas.com · **En català:** https://marribapergambes.cat

## Probar en local

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Abre http://localhost:8000.

## Actualizar el precio

En `index.html`, cambia los dos sitios para que coincidan:

1. **La calculadora:** `GAMBA` y `LANGOSTINO`, en €/kg y con punto decimal (`11.13`).
2. **El texto del pie:** busca `A 200 g por cabeza` y cambia el precio (con coma, `11,13`), el enlace a la fuente, el mercado y la fecha.
