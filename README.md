# 🔧 Pablo Collazo · Calculadora de Tubería Inox

Aplicación web progresiva (PWA) para cálculos de taller en tubería de acero inoxidable. Funciona **sin conexión** una vez instalada.

## 📱 Instalar en el móvil

### Android (Chrome)
1. Abre la URL de GitHub Pages en Chrome
2. Pulsa el menú `⋮` → **"Añadir a pantalla de inicio"**
3. Confirma → la app aparece como icono en tu escritorio

### iPhone / iPad (Safari)
1. Abre la URL en Safari
2. Pulsa el botón compartir `⬆` → **"Añadir a pantalla de inicio"**
3. Confirma → icono en el escritorio

---

## 🧮 Módulos incluidos

| Tab | Función |
|-----|---------|
| ⚙️ CALC | Bayoneta 45° · Corte de codo · Peso acero inox · Desarrollo de codo |
| 🔩 INJERTO | Tabla de corte para injerto universal (cualquier ángulo) |
| 📐 DESVÍO | Desvío con codos orientados (offset + ángulo / XYZ) |
| 📋 PLANTILLAS | Trunnion en codo · Zapato / boca de pescado |
| 🗂️ TUBOS | Catálogo inox DIN EN 10217-7 / ASTM A312 (series 5S, 10S, 40S, 80S) |
| 🔄 MÁS | Reducción cónica · Corte de reducción · Niple entre bridas · Volumen · Conversores |
| ⭕ CUERDA | Visualización interactiva de longitud de cuerda igual |
| 🌙 ARCO | Calculadora universal cuerda y arco de círculo (6 modos de entrada) |
| 📏 DIV | División de cuerda / arco / círculo completo con tabla de puntos |

---

## 🚀 Publicar en GitHub Pages

```bash
# 1. Crea un repositorio en GitHub (ej: tubero-calc)
# 2. Sube los archivos:
git init
git add .
git commit -m "Initial release"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/tubero-calc.git
git push -u origin main

# 3. En GitHub → Settings → Pages → Source: main / root
# 4. URL: https://TU_USUARIO.github.io/tubero-calc/
```

---

## 📁 Estructura de archivos

```
tubero-calc/
├── index.html          ← App completa (single file)
├── manifest.json       ← Configuración PWA
├── sw.js               ← Service Worker (caché offline)
├── icons/
│   ├── icon-72x72.png
│   ├── icon-96x96.png
│   ├── icon-128x128.png
│   ├── icon-144x144.png
│   ├── icon-152x152.png
│   ├── icon-192x192.png
│   ├── icon-384x384.png
│   ├── icon-512x512.png
│   ├── apple-touch-icon.png
│   ├── favicon-32x32.png
│   └── favicon-16x16.png
└── README.md
```

---

## ⚙️ Tecnologías

- **HTML5 / CSS3 / JavaScript** — sin frameworks, sin dependencias
- **PWA** — Service Worker + Web App Manifest
- **Fuentes** — Orbitron + Share Tech Mono + Exo 2 (Google Fonts)
- **Funciona offline** — toda la lógica es local

---

*Desarrollado para uso profesional en taller de tubería inoxidable.*
