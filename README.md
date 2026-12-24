# CSS-STEM-study-format

Snippet de CSS de diseño editorial para apuntes STEM (matemáticas, física, finanzas cuantitativas y programación) en **Obsidian** y **GitHub Pages (Quartz)**.

Organiza cada nota en cuatro bloques visuales con rejillas responsivas, recuadros dedicados para fórmulas en LaTeX, tipografía monoespaciada protegida para código y soporte automático para **modo oscuro y modo claro**.

---

## Características

- **Diseño en 4 bloques editoriales:** `intro`, `desarrollo`, `ejemplo` y `conclusion`.
- **Responsivo real (`@container` + `@media`):** se adapta al ancho disponible de la nota (laptop, tablet grande o pequeña, pantalla dividida y celular) sin romper columnas ni desbordar ecuaciones.
- **Doble paleta dinámica:**
  - **Modo oscuro:** acentos en morado (`#a371f7`) y énfasis/divisorias en verde (`#3fb950`).
  - **Modo claro:** acentos en rojo (`#d73a49`), negritas en verde bosque (`#22863a`) y divisorias en azul rey (`#0969da`).
- **Tipografía mixta:** `IBM Plex Serif` para lectura técnica prolongada y `JetBrains Mono` para bloques de código.
- **Compatible con Obsidian y Quartz v4:** funciona tanto en tu bóveda local como al publicar tus apuntes en la web.

---

## Instalación

### En Obsidian

1. Descarga el archivo `STEM-CSS-Snippet.css` y colócalo dentro de la carpeta `.obsidian/snippets/` de tu bóveda.
   Si usas Linux o macOS, puedes descargarlo directo desde la terminal:

   ```bash
   curl -fLo .obsidian/snippets/STEM-CSS-Snippet.css \
     "[https://raw.githubusercontent.com/xenoqed-art/CSS-STEM-study-format/main/STEM-CSS-Snippet.css](https://raw.githubusercontent.com/xenoqed-art/CSS-STEM-study-format/main/STEM-CSS-Snippet.css)"
   ```

2. Abre **Obsidian** → **Configuración** → **Apariencia** → **Fragmentos de CSS**.
3. Haz clic en el botón de recargar y activa **`STEM-CSS-Snippet`**.
4. Agrega la propiedad `cssclasses` al inicio de cada nota donde quieras aplicar el formato:

   ```yaml
   ---
   cssclasses:
     - Que_malote
   ---
   ```

*(Opcional: para ver la tipografía exacta, instala **IBM Plex Serif** y **JetBrains Mono** en tu sistema; si no están instaladas, el snippet usa `Georgia` y `monospace` automáticamente.)*

### En GitHub Pages (Quartz v4)

Copia el contenido de `STEM-CSS-Snippet.css` al final de `quartz/styles/custom.scss` y conserva `cssclasses: [Que_malote]` en el *frontmatter* de tus archivos `.md`.

---

## Plantilla de uso

Cada apunte se estructura combinando estos cuatro *callouts*:

| Callout | Distribución (Escritorio) | Función |
| :--- | :--- | :--- |
| `> [!intro]` | Imagen `65%` \| Texto `35%` | Portada visual o gráfica principal junto con el resumen inicial. |
| `> [!desarrollo]` | Texto `64%` \| Recurso `36%` | Explicación teórica, fórmulas recuadradas y gráfica/diagrama de apoyo. |
| `> [!ejemplo]` | Ancho completo (caja con encabezado) | Ejercicio resuelto o implementación en código. |
| `> [!conclusion]` | Ancho completo + doble línea final | Cierre conceptual y puntos clave para memorizar. |

Ejemplo completo listo para copiar en una nota nueva:

```markdown
---
cssclasses:
  - Que_malote
---

# Álgebra Lineal para Portafolios

> [!intro]
> ![Gráfica del portafolio](assets/portafolio.png)
>
> Resumen breve del tema: cómo los pesos de capital y la matriz de covarianza determinan el rendimiento esperado y el riesgo total de una cartera.

> [!desarrollo]
> El **retorno esperado** del portafolio es el producto punto entre el vector de pesos $w$ y el vector de retornos $r$:
>
> $$ > r_p = w \cdot r = \sum_{i=1}^{n} w_i r_i > $$
>
> La **varianza del portafolio** incorpora las correlaciones entre activos mediante la matriz de covarianza $\Sigma$:
>
> $$ > \sigma_p^2 = w^T \Sigma w > $$
>
> ![Matriz de covarianza](assets/covarianza.png)

> [!ejemplo] Ejemplo en Python
> ```python
> import numpy as np
>
> w = np.array([0.5, 0.3, 0.2])
> r = np.array([0.12, 0.10, 0.15])
> retorno = float(w @ r)
> ```

> [!conclusion] Conclusión
> **Regla clave:** la suma de los pesos siempre debe cumplir $\sum w_i = 1$, y la matriz de covarianza debe calcularse sobre **retornos** (no sobre precios) para evitar correlaciones espurias.
```

---

## Comportamiento responsivo

| Dispositivo / Ancho real del bloque | Comportamiento |
| :--- | :--- |
| **Escritorio / Tablet grande horizontal** (`> 780px`) | 2 columnas (`65% / 35%` en `intro`, `64% / 36%` en `desarrollo`) con texto justificado. |
| **Tablet mediana o con barra lateral** (`580px – 780px`) | Reequilibra columnas (`56% / 44%` y `58% / 42%`) y cambia a alineación izquierda para evitar huecos. |
| **Tablet pequeña vertical / Celular** (`< 580px`) | Apila en 1 sola columna con márgenes compactos y desplazamiento horizontal táctil para ecuaciones largas o código. |

---

## Personalización rápida

- **Cambiar colores:** edita las variables al inicio del archivo (`--accent`, `--bold-green`, `--divider-line` y `--divider-fill`) dentro de `.theme-dark` y `.theme-light`.
- **Cambiar el nombre de la clase:** reemplaza `.Que_malote` por el nombre que prefieras (por ejemplo, `.STEM`) en todo el archivo CSS y úsalo igual en `cssclasses`.

---

## Autor

Creado por [@xenoqed-art](https://github.com/xenoqed-art).
