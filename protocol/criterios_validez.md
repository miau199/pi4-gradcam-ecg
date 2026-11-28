# Criterios de validez de una corrida (fijados antes de abrir la prueba)

Una corrida cuenta para el hito solo si cumple **todos** estos criterios:

| # | Criterio | Umbral | Qué protege |
| --- | --- | --- | --- |
| 1 | AUROC en el fold 9 | ≥ 0.90 | Solo se explican modelos que saben detectar BBB |
| 2 | Reproducibilidad: re-evaluar el checkpoint guardado | diferencia máxima ≤ 1e-3 | Que el resultado se pueda repetir |
| 3 | Completitud de Integrated Gradients | mediana de \|δ\| relativo ≤ 0.05 (si no, se repite con 100 pasos) | Que IG esté bien calculado |
| 4 | Control positivo sintético: el modelo sintético aprende (exactitud ≥ 0.9, hasta 3 intentos) e IG ubica el rasgo plantado (≈120 ms) | ≥ 80 % de aciertos en el 5 % superior | Que el pipeline encuentre un rasgo conocido |
| 5 | Registro completo | run.yaml, curvas CSV y SHA-256 del modelo | Auditoría |

## Qué NO invalida una corrida

El control positivo y el sanity check de **Grad-CAM** se registran como **resultados**, no como criterios de validez. Si Grad-CAM falla esos controles, eso es un hallazgo sobre Grad-CAM (por ejemplo, por la baja resolución de la ResNet ×32), no un error del pipeline. El sanity check de IG también se reporta como resultado.

## Semillas

- Planeadas: 1 a 30 por arquitectura para el hito del 30 % (luego 31 a 100).
- Reservas: 101 a 110 por arquitectura, en orden, solo si faltan corridas válidas. Máximo 10.
- Toda corrida inválida queda registrada con su motivo y se reporta.

## Modos

- **Piloto:** solo fold 9. No toca el fold 10 ni Georgia.
- **Oficial:** fold 10 (108 BBB) y Georgia (108 BBB sorteados con semilla 2026). Solo después de publicar el prerregistro en OSF.
