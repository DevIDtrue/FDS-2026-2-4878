# FDS-2026-2-4878

## Objetivo del proyecto

Analizar las tendencias de los videos publicados en YouTube en Canadá a partir del
dataset "Trending YouTube Video Statistics", con el propósito de identificar patrones
de comportamiento de la audiencia, determinar los factores que influyen en la
popularidad del contenido y generar conocimiento útil para la toma de decisiones
estratégicas de una empresa de marketing digital. El proyecto sigue la metodología
CRISP-DM e incluye tanto un Análisis Exploratorio de Datos (EDA) como modelos
predictivos de regresión (estimación de vistas) y clasificación (predicción de
viralidad).

Trabajo final (TB2) del curso Fundamentos de Data Science (1ACC0216) — UPC, sección 4878.

## Integrantes

| Código | Nombres y apellidos | Rol |
|---|---|---|
| U202415138 | Yparraguirre Torres, Javier Andre | Business Project Sponsor |
| U20221G222 | Ruiz Soto, Diego Gilmer | Data Engineer |
| U202421979 | Nuñez Quispe, Mathias David | Data Analyst |
| U202413112 | Diaz Miñano, Salvador Arturo | Data Scientist |

## Descripción del dataset

El dataset utilizado es **Trending YouTube Video Statistics**, disponible originalmente
en [Kaggle](https://www.kaggle.com/datasets/datasnaek/youtube-new), filtrado para el
país de Canadá (CA). Contiene registros diarios de videos en tendencia entre noviembre
de 2017 y junio de 2018, con métricas de interacción (vistas, "me gusta", "no me gusta",
comentarios) e información de categoría, canal y fecha de publicación.

Para este proyecto, el dataset fue modificado agregando cuatro columnas geoespaciales
simuladas (`state`, `lat`, `lon`, `geometry`) con fines académicos; estos valores no
representan la ubicación real de la audiencia.

- **Archivo principal:** `CAvideos_cc50_202101.csv` (40,881 registros, 21 columnas)
- **Catálogo de categorías:** `CA_category_id.json`
- **Dataset preparado (salida del notebook):** `CAvideos_preparado.csv`,
  `CA_category_id_final.json`

El detalle completo de la descripción, limpieza y exploración de los datos se encuentra
en el informe adjunto (PDF).

## Conclusiones

- **Entertainment** es, por amplio margen, la categoría con mayor presencia en
  tendencias en Canadá (13,451 videos), seguida de News & Politics y People & Blogs.
- Al medir la proporción "me gusta"/"no me gusta" (una métrica más justa que no depende
  del volumen), las categorías mejor valoradas por la audiencia son **Gaming**, **Pets
  & Animals** y **Howto & Style**, mientras que Sports y News & Politics muestran mayor
  polarización.
- El volumen de videos en tendencia no es constante en el tiempo, con variaciones
  explicadas principalmente por la cobertura temporal parcial del dataset.
- El canal **SET India** es el más recurrente en tendencias, mientras que un 33.4% de
  los canales aparecen una sola vez en todo el período (distribución de cola larga).
- Para predecir el número de vistas de un video, el modelo **Random Forest** obtuvo el
  mejor desempeño (R² = 0.981, MAE ≈ 44,367 vistas), superando ampliamente a la
  Regresión Lineal (R² = 0.825) y al Árbol de Decisión (R² = 0.947).
- Anticipar si un video será viral **antes de su publicación** (sin usar métricas de
  interacción, para evitar fuga de datos) es un problema considerablemente más difícil:
  el modelo de Regresión Logística obtuvo un accuracy de 0.803 y un recall de solo
  0.444 para la clase "Viral".
- Las columnas geoespaciales (`state`, `lat`, `lon`, `geometry`) fueron asignadas de
  forma aleatoria con fines académicos; cualquier hallazgo relacionado con provincias
  canadienses debe interpretarse como ilustrativo del método, no como un resultado
  geográfico real.

El detalle completo de conclusiones de negocio, técnicas, limitaciones y trabajo futuro
se encuentra en la sección 5 del informe adjunto (PDF).

## Cómo ejecutar el proyecto

Este proyecto usa [uv](https://docs.astral.sh/uv/) para gestionar dependencias.

```bash
git clone <url-del-repositorio>
cd FDS-2026-2-4878
uv sync
uv run jupyter notebook code/upc-2026-02-4878-4-tf.ipynb
```

El notebook asume que la carpeta `data/` se encuentra al mismo nivel que `code/`
(rutas relativas).

## Licencia de uso

Este proyecto se distribuye bajo la licencia [MIT](LICENSE). En resumen: se permite
usar, copiar, modificar y distribuir este trabajo libremente, siempre que se mantenga
el aviso de copyright original; se entrega "tal cual", sin garantías de ningún tipo.
