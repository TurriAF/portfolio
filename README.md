# Portfolio (Astro)

Mi primera web personal: una página de presentación con secciones de **sobre mí, experiencia, habilidades, proyectos y contacto**.

> Mi portfolio actual es **[DavidOS](https://github.com/TurriAF/davidos)** → https://davidaguilar.netlify.app

![Captura del portfolio](docs/captura.webp)

## Tecnologías

- **Astro** como generador de sitio estático.
- **React** para los componentes interactivos (proyectos y animaciones al hacer scroll).
- **Tailwind CSS** e iconos de Iconify y Lucide.
- **TypeScript** para los datos (`src/data/portfolio.ts`).
- Formulario de contacto con **Netlify Forms** y página de confirmación.

## Cómo ejecutarlo

Necesitas Node.js 22 o superior.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # genera dist/
```

## Estructura

```
src/
  components/   secciones de la página (Hero, SobreMi, Experiencia…)
  data/         contenido en un único archivo (portfolio.ts)
  layouts/      plantilla base
  pages/        index y página de confirmación del formulario
```
