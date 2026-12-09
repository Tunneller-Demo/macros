# Calculadora de macros

Responde seis preguntas y obtén en menos de un minuto tus calorías objetivo, tus macros del día y un plan de 3, 4 o 5 comidas. Es orientativa, funciona solo en el navegador y no guarda nada entre visitas.

**Pruébala:** https://tunneller-demo.github.io/macros/

![Resultados de la calculadora: calorías objetivo, macros del día y plan de 4 comidas](docs/captura.png)

Construida con Tunneller, como ejemplo público de lo que construye a partir de una idea poco definida.

## Cómo ejecutar

Necesitas Node 24 y npm.

```sh
npm ci        # instala las dependencias
npm run dev   # arranca el servidor de desarrollo
```

Abre la URL que muestra Vite y añádele `/macros/` (por ejemplo, http://localhost:5173/macros/): la app se publica bajo esa ruta.

Otros comandos:

- `npm test`: pasa las pruebas con Vitest.
- `npm run typecheck`: comprueba los tipos de TypeScript.
- `npm run build`: comprueba los tipos y genera la versión de producción en `dist/`.
- `npm run preview`: sirve en local la versión generada por `npm run build`.
