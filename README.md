# PI4 · Fidelidad de Grad-CAM en ECG

**Autor:** Diego Rueda · Facultad de Ingeniería, UNIS · Línea ISCC (IA)

**Pregunta:** ¿los mapas Grad-CAM de una CNN 1D que detecta bloqueo de rama completo (BBB) en ECG de 12 derivaciones son más fieles al modelo que un mapa aleatorio y que Integrated Gradients, y se sostiene esa ventaja en un hospital externo?

## Diseño en una línea

200 corridas (2 arquitecturas × 100 semillas). Cada corrida = un modelo entrenado + evaluación de 3 métodos (Grad-CAM, IG, azar) en 2 dominios (PTB-XL fold 10 y Georgia) + controles. Métrica principal: ganancia de fidelidad (FG) por borrado progresivo. Hito 30 % = 60 corridas válidas.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `notebooks/` | Notebooks de Kaggle en orden de ejecución |
| `src/` | Código reutilizable (se llenará a partir del notebook 02) |
| `protocol/` | Reglas fijadas antes de ver la prueba: mapeo de etiquetas, criterios de validez |
| `results/` | Salidas pequeñas: cohorte, conteos, figuras, fichas YAML. **Nunca datos crudos** |

## Avance

| Fecha | Notebook | Entregable | Estado |
| --- | --- | --- | --- |
| 30 nov 2026 | `01_datos_y_cohorte` | Datos verificados, cohorte, muestra de evaluación, 3 figuras | En curso |
| 3 dic 2026 | `02_preprocesamiento_y_modelo` | Primer modelo con AUROC en fold 9 | Pendiente |
| 7 dic 2026 | `03_explicaciones_y_borrado` | Grad-CAM, IG, azar, curvas de borrado, controles | Pendiente |
| 10 dic 2026 | `04_piloto` | 4 corridas piloto, tiempo por corrida, prerregistro OSF | Pendiente |

## Cómo reproducir

1. En Kaggle: *New Notebook → File → Import Notebook* y sube el notebook.
2. *Settings → Internet: On*. Acelerador *None* para el notebook 01 y *GPU T4* desde el 02.
3. *Run All*. Las salidas quedan en `/kaggle/working/results/`.

Los datos se descargan siempre de la fuente oficial y se verifican con SHA-256; este repositorio no los redistribuye.

## Datos y licencias

- **PTB-XL v1.0.3:** Wagner, P., Strodthoff, N., Bousseljot, R.-D., *et al.* (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data*. https://doi.org/10.13026/kfzx-aw45. Licencia CC BY 4.0.
- **Georgia 12-lead ECG (PhysioNet/CinC Challenge 2021, v1.0.3):** Reyna, M., Sadr, N., Gu, A., *et al.* (2022). Will Two Do? Varying Dimensions in Electrocardiography. PhysioNet. https://doi.org/10.13026/34va-7q14. Licencia CC BY 4.0.
- Goldberger, A., *et al.* (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.

## Privacidad

Solo se usan datos públicos desidentificados por sus autores. Se cargan únicamente identificador, paciente (para partir sin fuga), fold y etiquetas; edad, sexo y fechas no entran al pipeline. No se cruzan fuentes ni se intenta reidentificar a nadie.
