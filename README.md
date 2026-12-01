# Matriz de Leopold – Evaluación de Impactos Ambientales

**Autora:** LUZ PILAR ARI VALENCIA

Aplicación web interactiva para editar una matriz de Leopold, calcular impactos y consultar resultados globales y por componente ambiental.

## Funcionalidades

- Matriz editable con magnitud (M) e importancia (I).
- Cálculo automático al cambiar los valores.
- Resultados globales y por componente.
- Rango global y rango ponderado con interpretación.
- Exportación de resultados a CSV.
- Impresión o guardado de resultados como PDF.
- Diseño adaptable a computadora, tablet y celular.
- No requiere instalación de Python ni servidor: funciona en el navegador.

## Cómo usar localmente

1. Descarga o descomprime el ZIP.
2. Abre `index.html` con Chrome, Edge o Firefox.
3. Modifica los valores de la matriz. Los resultados se actualizan automáticamente.

> La fuente Nunito se carga desde Google Fonts; si no hay conexión, se usará una fuente alternativa.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html` y este `README.md` a la raíz del repositorio.
3. En el repositorio, entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera la publicación. GitHub mostrará el enlace de tu página en esa misma sección.

## Fórmulas incluidas

- Impacto ponderado por interacción: `M × I`.
- Rango global: `Σ(M × I) / (10 × ΣI) × 100`.
- Rango ponderado: `Σ(M × I) / ΣI`.

La escala de interpretación porcentual es un criterio académico operativo incorporado en esta interfaz; no se presenta como escala legal universal.

## Créditos

Desarrollado por **LUZ PILAR ARI VALENCIA**.
