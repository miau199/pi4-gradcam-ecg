# Mapeo de etiquetas (fijado antes de abrir la prueba)

## PTB-XL v1.0.3 (dominio interno)

Fuente: columna `scp_codes` de `ptbxl_database.csv`; se consideran diagnósticas las etiquetas con `diagnostic == 1` en `scp_statements.csv`.

| Clase | Regla |
| --- | --- |
| BBB (positivo) | Tiene `CLBBB` o `CRBBB` |
| NORM (negativo) | Su única etiqueta diagnóstica es `NORM` (las etiquetas de ritmo, como `SR`, no cuentan) |
| Excluido | Bloqueo incompleto (`ILBBB`, `IRBBB`) o cualquier otra etiqueta diagnóstica |

Decisión pendiente de documentar tras el notebook 01: si se exige un *likelihood* mínimo para las etiquetas BBB (el notebook reporta su distribución).

## Georgia (PhysioNet/CinC Challenge 2021, dominio externo)

Fuente: línea `#Dx:` de cada `.hea` (códigos SNOMED-CT). El Challenge trata RBBB ≡ CRBBB y LBBB ≡ CLBBB.

| Código SNOMED-CT | Abreviatura | Clase |
| --- | --- | --- |
| 733534002 | CLBBB | BBB |
| 164909002 | LBBB | BBB |
| 713427006 | CRBBB | BBB |
| 59118001 | RBBB | BBB |
| 713426002 | IRBBB | Excluido |
| 251120003 | ILBBB | Excluido |
| 426783006 | NSR | NORM, solo si es la única etiqueta |

Cualquier otro código hace que el registro quede excluido, salvo que también tenga un código BBB.

## Muestra de evaluación

- Interna: todos los BBB del fold 10.
- Externa: el mismo número de BBB de Georgia con duración ≥ 10 s, sorteados con semilla 2026.
- La lista queda congelada en `results/muestra_evaluacion.csv` y es la misma para las 200 corridas.
