# piloto-calidad-software

## Matriz de Trazabilidad

| Requisito |     Prueba    | Defecto | Corrección |  Estado  |
|:---------:|:-------------:|:-------:|:----------:|:--------:|
| RQ-01     | test_menor    | —       | —          | Aprobado |
| RQ-02     | test_umbral   | INC-01  | FIX-01     | Aprobado |
| RQ-02     | test_mayor    | —       | —          | Aprobado |
| RQ-03     | test_negativo | —       | —          | Aprobado |

## Indicador de calidad

|               Indicador               | Resultado esperado |
|:-------------------------------------:|:------------------:|
| Requisitos definidos                  | 3                  |
| Pruebas ejecutadas                    | 4                  |
| Pruebas aprobadas después de corregir | 4                  |
| Defectos encontrados                  | 1                  |
| Defectos corregidos                   | 1                  |
| Cobertura de requisitos               | 100 %              |
| Cumplimiento de pruebas               | 100 %              |

## Lista de revisión

Se definieron los requisitos:
[x] Se creó el repositorio.
[x] Se guardó la versión inicial.
[x] Se ejecutó el análisis estático.
[x] Se ejecutaron las pruebas iniciales.
[x] Se registró el defecto DEF-01.
[x] Se aplicó la corrección FIX-01.
[x] Se ejecutaron nuevamente las pruebas.
[x] Se elaboró la matriz de trazabilidad.
[x] Se calcularon los indicadores.

## Mejora del proceso

|        Elemento       |                                            Descripción                                            |
|:---------------------:|:-------------------------------------------------------------------------------------------------:|
| Problema identificado | El defecto del límite no fue detectado antes de ejecutar las pruebas.                             |
| Acción de mejora      | Revisar los límites de las condiciones y agregar pruebas para valores iguales, menores y mayores. |
| Responsable           | Estudiante encargado del piloto.                                                                  |
| Plazo                 | Siguiente ciclo de desarrollo.                                                                    |
| Indicador             | Porcentaje de requisitos con pruebas de límites.                                                  |
| Meta                  | 100 %                                                                                             |
