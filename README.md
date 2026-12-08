# 🍔 Shelly's Burgers – Web oficial

> Web de **Shelly's Burgers**, hamburguesería de smash burgers con dos locales en Ciudad Real.
> ✅ **En producción** y usada por clientes reales: **[shellysburgers.com](https://shellysburgers.com)**

## ✨ Funcionalidades

- **Carta dinámica** por categorías (hamburguesas, complementos, postres y bebidas) con filtro.
- **Hamburguesa del mes** con su propia página.
- **Pedidos online** mediante enlaces directos a Glovo y WhatsApp.
- Información de locales, horarios, ubicación y contacto.
- **Contenido editable sin tocar código**: la carta y la hamburguesa del mes se leen de ficheros JSON, así el negocio puede actualizarlas fácilmente.
- **SEO técnico**: títulos y meta descripciones por página (`react-helmet-async`), dominio propio y HTTPS.
- **Rendimiento**: imágenes optimizadas a WebP con un script propio (`sharp`).
- Diseño responsive y animaciones con Framer Motion.

## 🛠️ Tecnologías

| Área | Herramientas |
|---|---|
| Frontend | React 18, Vite, React Router |
| Estilos | Tailwind CSS, PostCSS |
| Animaciones | Framer Motion |
| SEO | react-helmet-async |
| Despliegue | Vercel (SPA con rewrites), dominio propio con HTTPS |

## 🧱 Arquitectura

```
public/data/productos.json        →  hook useProducts       →  Carta (MenuSection, ProductCard)
public/data/hamburguesa-mes.json  →  hook useBurgerOfMonth  →  Página "Burger del mes"
src/utils/constants.js            →  enlaces de Glovo, teléfonos y datos del negocio en un solo sitio
```

```
src/
├── components/   layout (Navbar, Footer) · home · menu · ui
├── pages/        Home, Menu, About, Contact, BurgerDelMes
├── hooks/        useProducts, useBurgerOfMonth
├── utils/        constantes y helpers de imágenes
└── styles/
scripts/          utilidades (conversión de imágenes a WebP)
```

## ▶️ Ejecutar en local

```bash
npm install
npm run dev       # servidor de desarrollo
npm run build     # build de producción
```

📘 Guía para actualizar la carta, imágenes y enlaces: [`docs/GUIA-CONTENIDO.md`](docs/GUIA-CONTENIDO.md)

## 👤 Autor

Diseñada, desarrollada y mantenida por **Oussama Abbassa**
[LinkedIn](https://www.linkedin.com/in/oussama-abbassa-292702380) · [GitHub](https://github.com/Ousch1)
