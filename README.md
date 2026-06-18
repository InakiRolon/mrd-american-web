# MRD American — Web

Sitio web de **MRD American** — ropa importada y original (Campana · Zárate).
Página estática (un solo `index.html` + carpeta `assets/`), sin build ni dependencias.

🔗 Instagram: [@mrd_americancampana](https://instagram.com/mrd_americancampana) · Tienda: [mrdamerican.me](https://mrdamerican.me)

## 🚀 Cómo publicarla en Vercel

1. Entrá a [vercel.com](https://vercel.com) e iniciá sesión.
2. **Add New… → Project** e importá este repositorio de GitHub.
3. Dejá todo por defecto (Framework Preset: **Other**, sin comando de build) y dale **Deploy**.
4. En 1 minuto queda online. Después podés conectar un dominio propio si querés.

> Es un sitio estático: Vercel lo sirve tal cual, no hace falta configurar nada más.

## ⚙️ Datos para completar

Estos valores están como **placeholder** dentro de `index.html`. Buscá el bloque
`CONFIG` al final del archivo (dentro de `<script>`) y reemplazá:

| Dato | Dónde | Cómo |
|------|-------|------|
| **WhatsApp** | `const WHATSAPP = "5491100000000";` | Poné el número real en formato internacional sin `+`, `0` ni `15`. Ej: `54 9 3489 123456` → `5493489123456` |
| **Horarios** | buscar `horario a confirmar` | Reemplazá por el horario real del local |
| **Email** | sección Contacto | Opcional |

El WhatsApp activa: el botón flotante, el del hero, el "Consultar stock" de productos agotados y el formulario de contacto.

## 📁 Estructura

```
index.html              ← toda la web (HTML + CSS + JS)
assets/
  logo-mrd.png          ← logo
  instagram/            ← fotos del feed de Instagram
  productos/            ← fotos de productos (de la tienda)
```
