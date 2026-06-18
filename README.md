<div align="center">

# Estadística Inferencial Aplicada
### A/B Test de Conversión Web | Excel

Proyecto de análisis estadístico de punta a punta sobre un **experimento A/B** de una tienda online. Toma los datos crudos de **4.000 visitantes** y decide, con evidencia y no con corazonada, si una nueva página de producto realmente aumenta la conversión. Recorre el flujo completo de un analista: estadística descriptiva, detección de outliers, **prueba de hipótesis (Chi-cuadrado)** e **intervalo de confianza**, hasta una recomendación de negocio cuantificada.

<br>

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Estadística](https://img.shields.io/badge/Estadística-Inferencial-4479A1?style=for-the-badge)
![A/B Testing](https://img.shields.io/badge/A%2FB_Testing-Chi--cuadrado-025E8C?style=for-the-badge)
![Intervalos](https://img.shields.io/badge/Intervalo_de_Confianza-95%25-376C2E?style=for-the-badge)
![License](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Estado-Completado-success?style=for-the-badge)

</div>

---

## Tabla de contenidos

- [Resumen del proyecto](#resumen-del-proyecto)
- [Objetivo y preguntas de negocio](#objetivo-y-preguntas-de-negocio)
- [Dataset](#dataset)
- [Stack y herramientas](#stack-y-herramientas)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Metodología y flujo de trabajo](#metodología-y-flujo-de-trabajo)
- [Análisis estadístico](#análisis-estadístico)
- [Hallazgos clave](#hallazgos-clave)
- [Visualizaciones](#visualizaciones)
- [Cómo reproducir](#cómo-reproducir)
- [Habilidades demostradas](#habilidades-demostradas)
- [Autor](#autor)
- [Licencia](#licencia)

---

## Resumen del proyecto

Análisis completo de un **A/B test de conversión**, planteado como lo haría un analista de datos / BI frente a un cliente real. Una tienda online probó dos versiones de su página de producto —la **actual** (control) y una **nueva** (variante)— sobre 4.000 visitantes asignados al azar. El objetivo no es solo ver qué versión vendió más, sino **demostrar estadísticamente si la diferencia es real o producto del azar**, medir su tamaño y traducirla a impacto de negocio.

> Proyecto de portafolio orientado a un perfil de **Analista de Datos Junior**.

La idea de fondo: una diferencia en la muestra no alcanza para decidir. Lo que convierte un número en una decisión es la prueba de hipótesis, el intervalo de confianza y la traducción a lenguaje de negocio.

---

## Objetivo y preguntas de negocio

Convertir el resultado de un experimento en una recomendación accionable:

- ¿La página nueva **aumenta la conversión**, o la diferencia observada es casualidad?
- Si la mejora es real, **¿de qué tamaño** es y con cuánta certeza?
- ¿Cuántas **ventas adicionales** representa a escala mensual?
- ¿Se recomienda **lanzar** la página nueva a todos los visitantes?

---

## Dataset

**`ab_test_tienda.csv`** — dataset simulado para práctica de portafolio, 4.000 filas (2.000 visitantes por grupo).

| Columna | Tipo | Descripción |
|---|---|---|
| `usuario_id` | texto | Identificador único del visitante |
| `grupo` | categoría | `control` (página actual) o `variante` (página nueva) |
| `convirtio` | 0/1 | 1 si el usuario compró, 0 si no |
| `monto_compra` | número (₡) | Monto de la compra; 0 si no convirtió |

> Detalle clave del diseño: la asignación a control/variante es **aleatoria**, requisito para que la comparación sea válida y la diferencia se pueda atribuir a la página y no a un sesgo de muestreo.

---

## Stack y herramientas

| Herramienta | Uso en el proyecto |
|---|---|
| **Microsoft Excel** | Tablas dinámicas, fórmulas estadísticas y dashboard de resumen |
| `PRUEBA.CHICUAD` | Prueba de hipótesis Chi-cuadrado (p-valor) |
| `DESVEST.M`, `CUARTIL`, `PROMEDIO` | Estadística descriptiva y detección de outliers |
| Fórmulas de IC | Error estándar, margen de error e intervalo de confianza del lift |

---

## Estructura del repositorio

```text
Estadistica-Inferencial-AB-Test/
├── Datos/
│   └── ab_test_tienda.csv          # Dataset crudo del experimento (4.000 filas)
├── Excel/
│   ├── Analisis_AB_Test.xlsx       # Libro de análisis, 3 hojas en capas:
│   │     · Datos                   #   · datos crudos (intactos)
│   │     · Análisis                #   · descriptivas, tablas observada/esperada, Chi², IC
│   │     · Resumen                 #   · dashboard ejecutivo del experimento
│   └── capturas/
│       └── resumen.png             # Imagen resumen del experimento (usada en este README)
├── post_linkedin.md                # Borrador de publicación para LinkedIn
├── README.md
└── LICENSE
```

---

## Metodología y flujo de trabajo

El proyecto sigue un flujo en capas, separando datos crudos, cálculo y presentación:

**Datos crudos  ->  Análisis estadístico  ->  Dashboard de decisión**

1. **Exploración y limpieza.** Descriptivas del monto de compra y detección de outliers (Z-score e IQR) para entender la calidad del dato antes de concluir nada.
2. **Prueba de hipótesis.** Tabla de contingencia observada vs esperada y prueba Chi-cuadrado para decidir si la diferencia de conversión es real.
3. **Cuantificación.** Intervalo de confianza del 95% para medir el tamaño de la mejora.
4. **Decisión.** Traducción de los resultados a impacto de negocio y recomendación.

---

## Análisis estadístico

Cada bloque del análisis responde una parte de la pregunta de negocio:

| Bloque | Técnica | Qué resuelve |
|---|---|---|
| Descriptivas y limpieza | Media, mediana, desviación, IQR, Z-score | Entender el monto de compra y aislar outliers |
| Tasa de conversión | Proporciones | % de visitantes que compran en cada grupo |
| Prueba de hipótesis | **Chi-cuadrado** (`PRUEBA.CHICUAD`) | ¿La diferencia de conversión es real o azar? |
| Tamaño del efecto | **Intervalo de confianza 95%** del lift | ¿Entre qué valores está la mejora real? |
| Impacto de negocio | Proyección sobre tráfico mensual | Ventas adicionales esperadas por mes |

**Hipótesis planteadas:**

- **H₀ (nula):** la página nueva no cambia la tasa de conversión (la diferencia es azar).
- **H₁ (alterna):** la página nueva sí cambia (aumenta) la tasa de conversión.

**Lógica de decisión:** se rechaza H₀ si el p-valor < 0.05. La prueba Chi-cuadrado compara las compras observadas (186 y 258) contra las esperadas bajo H₀ (222 en cada grupo, la tasa global de 11,1%), y mide si la brecha es demasiado grande para ser casualidad.

---

## Hallazgos clave

### Resultado del experimento

- **La página nueva gana de forma estadísticamente significativa.** La conversión sube de **9,3%** (control: 186/2.000) a **12,9%** (variante: 258/2.000).
- **p-valor = 0,0003** (Chi-cuadrado). Muy por debajo de 0,05: si las dos páginas fueran iguales, una diferencia así ocurriría por azar solo **3 veces de cada 10.000**. No es casualidad.

### Tamaño de la mejora

- **Lift de +3,6 puntos porcentuales** de conversión.
- **Intervalo de confianza del 95%: [1,66% , 5,54%].** La mejora real está en ese rango; como **no incluye el 0**, confirma el resultado de la prueba de hipótesis.

### Impacto de negocio

- Con un tráfico de **50.000 visitas/mes**, la página nueva generaría **~1.800 compras adicionales por mes** (escenario medio), en un rango de **850 a 2.750** según el intervalo de confianza.

### Calidad de datos (EDA)

- El **monto de compra mediano** es de **₡20.000**. La media cruda (**₡24.399**) está inflada por **28 pedidos atípicos** (compras corporativas grandes, hasta ₡202.565) detectados con el método IQR.
- Tras aislar esos outliers, la media baja a **~₡20.290** — cerca de la mediana. Lección aplicada: ante datos con cola, **se reporta la mediana**, no la media.

### Recomendación

> Lanzar la página nueva. La mejora de conversión (9,3% → 12,9%) es real y no casualidad (p = 0,0003). A escala mensual se esperan entre 850 y 2.750 compras adicionales (escenario medio ~1.800). Salvedad: el test corrió por tiempo limitado; conviene monitorear las primeras semanas tras el despliegue y confirmar que el monto promedio por compra se mantenga.

---

## Visualizaciones

<div align="center">

![Resumen del experimento A/B](Excel/capturas/resumen.png)

*Dashboard resumen del experimento: tasas de conversión, significancia estadística (Chi²), intervalo de confianza y recomendación de negocio.*

</div>

---

## Cómo reproducir

1. **Cargar los datos.** Abrir `Datos/ab_test_tienda.csv` e importarlo a la hoja `Datos` del libro de Excel.
2. **Construir el análisis.** En la hoja `Análisis`: calcular las tasas de conversión, armar la tabla observada y la esperada, aplicar `=PRUEBA.CHICUAD(observado; esperado)` para el p-valor, y las fórmulas de error estándar e intervalo de confianza del lift.
3. **Resumir.** La hoja `Resumen` consolida los KPIs del experimento en un dashboard listo para presentar.

---

## Habilidades demostradas

- Diseño e interpretación de un **A/B test** de punta a punta.
- **Prueba de hipótesis** (Chi-cuadrado), planteamiento de H₀/H₁ e interpretación correcta del p-valor.
- **Intervalos de confianza** y lectura del tamaño del efecto.
- **Detección de outliers** (Z-score e IQR) y estadística descriptiva con criterio (media vs mediana).
- Excel analítico: fórmulas estadísticas, tablas dinámicas y dashboard en capas (datos / análisis / resumen).
- Comunicación de resultados traducidos a **decisión e impacto de negocio**.

---

## Autor

**Ale (Daniel Raudes)**, Analista de Datos Junior (Costa Rica).
GitHub: [@ADRaudes](https://github.com/ADRaudes)

---

## Licencia

Distribuido bajo licencia **MIT**. Ver el archivo [`LICENSE`](LICENSE) para más detalle.
