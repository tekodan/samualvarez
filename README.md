# Samu Alvarez — Portafolio Personal

Portafolio personal y blog de café de especialidad de **Ian Samuel Álvarez (Samu Alvarez)** — Barista certificado por la Specialty Coffee Association (SCA, niveles Básico y Medio) y estudiante de Administración de Empresas en la Universidad de Antioquia (Medellín, Colombia).

Construido con **Astro 5** (basado en la plantilla *Quiet Bar*) y desplegable como sitio estático con **Docker + Nginx**.

## Estructura del Proyecto

```text
samualvarez/
├── Dockerfile               # Build multi-stage (node:22-alpine → nginx:alpine)
├── nginx.conf               # Configuración Nginx (gzip + cache de assets)
├── astro.config.mjs
├── package.json
├── public/                  # Imágenes y recursos estáticos servidos
└── src/
    ├── components/          # Navbar, Header, Menu, Gallery, Press, Contact, etc.
    ├── content/articles/    # Artículos del blog en Markdown
    ├── data/site.json       # Datos centrales del portafolio, galería y SEO
    ├── layouts/Layout.astro
    ├── pages/               # index, sobre-mi, articles/, 404
    └── styles/global.css
```

## Desarrollo Local

```bash
npm install
npm run dev      # Servidor de desarrollo (expuesto con --host)
npm run build    # Compilar sitio estático en dist/
npm run preview  # Previsualizar compilación con Astro
npm run start    # Servir dist/ en el puerto 4321 con npx serve
```

## Despliegue con Docker

```bash
docker build -t samualvarez .
docker run -p 8080:80 samualvarez
```
