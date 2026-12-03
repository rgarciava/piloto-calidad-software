# Alumno: Ronald Pablo Garcia Valdivia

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
- [x] Se creó el repositorio.
- [x] Se guardó la versión inicial.
- [x] Se ejecutó el análisis estático.
- [x] Se ejecutaron las pruebas iniciales.
- [x] Se registró el defecto DEF-01.
- [x] Se aplicó la corrección FIX-01.
- [x] Se ejecutaron nuevamente las pruebas.
- [x] Se elaboró la matriz de trazabilidad.
- [x] Se calcularon los indicadores.

## Mejora del proceso

|        Elemento       |                                            Descripción                                            |
|:---------------------:|:-------------------------------------------------------------------------------------------------:|
| Problema identificado | El defecto del límite no fue detectado antes de ejecutar las pruebas.                             |
| Acción de mejora      | Revisar los límites de las condiciones y agregar pruebas para valores iguales, menores y mayores. |
| Responsable           | Estudiante encargado del piloto.                                                                  |
| Plazo                 | Siguiente ciclo de desarrollo.                                                                    |
| Indicador             | Porcentaje de requisitos con pruebas de límites.                                                  |
| Meta                  | 100 %                                                                                             |





##Ejercicios propuestos

## P1. Ficha de proceso

Esta ficha describe cómo organizar y ejecutar el piloto

|       Campo       |                                                  Información                                                  |
|:-----------------:|:-------------------------------------------------------------------------------------------------------------:|
| Versión           | 1.0                                                                                                           |
| Objetivo          | Aplicar un proceso de aseguramiento y control de calidad para identificar y corregir defectos en un programa. |
| Alcance           | Verificación de una función Python que calcula descuentos en una tienda.                                      |
| Brechas iniciales | No existía un proceso documentado de pruebas y no se verificaban adecuadamente los valores límite.            |
| Entradas          | Requisitos RQ-01, RQ-02 y RQ-03, código fuente y casos de prueba.                                             |
| Responsable       | Estudiante encargado del piloto.                                                                              |
| Salidas           | Código corregido, pruebas ejecutadas, incidencia registrada, matriz de trazabilidad e indicadores.            |

Secuencia de actividades y responsabilidades

|         Actividad         | Responsable |         Salida         |
|:-------------------------:|:-----------:|:----------------------:|
| Definir requisitos        | Ronald Garcia  | Lista de requisitos    |
| Crear repositorio         | Ronald Garcia  | Repositorio GitHub     |
| Registrar versión inicial | Ronald Garcia  | Commit inicial         |
| Ejecutar controles        | Ronald Garcia  | Resultados de Actions  |
| Registrar defecto         | Ronald Garcia  | INC-01                 |
| Corregir código           | Ronald Garcia  | Commit correctivo      |
| Repetir pruebas           | Ronald Garcia  | Segunda ejecución      |
| Evaluar resultados        | Ronald Garcia  | Indicadores y decisión |

Criterios de aceptación:
- Las cuatro pruebas funcionales deben aprobarse.
- Ruff no debe reportar hallazgos.
- Los tres requisitos deben tener pruebas asociadas y evidencias.
- No deben existir defectos de severidad alta abiertos.
Adaptación y justificación:

Se utilizó GitHub como repositorio, GitHub Actions para automatizar los controles y una tabla Kanban en README.md para organizar las actividades. Esta adaptación permite realizar el piloto individualmente sin necesitar herramientas adicionales de gestión.

## P2. Tablero Kanban

|  ID |             Tarea            |   Estado   | Responsable |     Criterio de cierre     |
|:---:|:----------------------------:|:----------:|:-----------:|:--------------------------:|
| T01 | Definir requisitos y alcance | Hecho      | Ronald Garcia  | Requisitos documentados    |
| T02 | Crear repositorio y archivos | Hecho      | Ronald Garcia  | Archivos guardados         |
| T03 | Ejecutar primera versión     | Hecho      | Ronald Garcia  | Fallo inicial registrado   |
| T04 | Registrar INC-01             | Pendiente* | Ronald Garcia  | Incidencia documentada     |
| T05 | Corregir defecto             | Pendiente* | Ronald Garcia  | Código corregido           |
| T06 | Ejecutar pruebas finales     | Pendiente  | Ronald Garcia  | Cuatro pruebas aprobadas   |
| T07 | Completar trazabilidad       | Pendiente  | Ronald Garcia  | Tres requisitos vinculados |
| T08 | Evaluar liberación           | Pendiente  | Ronald Garcia  | Acta completada            |

## P3. Registro de incidencia

Esta plantilla corresponde al defecto encontrado en la primera ejecución.

|         Campo         |              Información              |
|:---------------------:|:-------------------------------------:|
| ID                    | INC-01                                |
| Requisito y prueba    | RQ-02 / test_umbral                   |
| Versión inicial       | v1.0                                  |
| Pasos de reproducción | Ejecutar total(100)                   |
| Resultado esperado    | 90                                    |
| Resultado observado   | 100                                   |
| Severidad             | Alta                                  |
| Cambio correctivo     | Cambiar monto > 100 por monto >= 100  |
| Repetición            | Pendiente de segunda ejecución        |
| Estado                | Abierto hasta verificar la corrección |

Registro de la primera ejecución: https://github.com/rgarciava/piloto-calidad-software/actions/runs/47008871933

## P4. Matriz de trazabilidad

Esta matriz relaciona los requisitos con sus pruebas y resultados.

| Requisito |       Criterio       |     Prueba    | Versión | Resultado inicial | Incidencia |
|:---------:|:--------------------:|:-------------:|:-------:|:-----------------:|:----------:|
| RQ-01     | 99 devuelve 99       | test_menor    | v1.0    | Aprobado          | —          |
| RQ-02     | 100 devuelve 90      | test_umbral   | v1.0    | Fallido           | INC-01     |
| RQ-02     | 101 devuelve 91      | test_mayor    | v1.0    | Aprobado          | —          |
| RQ-03     | -1 genera ValueError | test_negativo | v1.0    | Aprobado          | —          |

## P5. Tablero de control

Aquí se registran los indicadores de calidad y se comparan con las metas establecidas.

|        Indicador        | Línea base | Valor final esperado |  Meta |
|:-----------------------:|:----------:|:--------------------:|:-----:|
| Pruebas aprobadas       | 75 %       | 100 %                | 100 % |
| Trazabilidad validada   | 66,7 %     | 100 %                | 100 % |
| Defectos altos abiertos | 1          | 0                    | 0     |
| Hallazgos Ruff          | 0          | 0                    | 0     |

Interpretación:
- Pruebas aprobadas: inicialmente se aprobaron 3 de 4 pruebas.
- Trazabilidad: se validaron 2 de los 3 requisitos.
- Defectos altos abiertos: se encontró una incidencia que todavía debe corregirse y verificarse.
- Análisis estático: Ruff no encontró errores después de corregir el formato de los imports.
Decisión inicial: no autorizar la liberación porque existe un defecto de severidad alta y no se han cumplido todas las metas.

## P6. Acta de revisión y mejora

Esta plantilla sirve para evaluar si el proceso fue correctamente aplicado.

|          Criterio          | Estado inicial |           Evidencia          |                                  Hallazgo                                 |
|:--------------------------:|:--------------:|:----------------------------:|:-------------------------------------------------------------------------:|
| Proceso definido           | Parcial        | README.md                    | Se necesita completar la ficha del proceso.                               |
| Aplicación demostrada      | Parcial        | Primera ejecución de Actions | Se reprodujo el defecto, falta verificar la corrección.                   |
| Evidencia coherente        | Parcial        | Matriz de trazabilidad       | Falta incorporar la segunda ejecución.                                    |
| Preparación organizacional | Pendiente      | Registro del piloto          | No se cuenta con revisión independiente ni aplicación en otros proyectos. |

Propuesta de mejora:

|    Campo    |                                              Descripción                                             |
|:-----------:|:----------------------------------------------------------------------------------------------------:|
| Hallazgo    | No se detectó inicialmente el error en el límite de aplicación del descuento.                        |
| Acción      | Incorporar pruebas de valores límite para todos los requisitos que involucren condiciones numéricas. |
| Responsable | Estudiante encargado del piloto.                                                                     |
| Plazo       | Siguiente ciclo de desarrollo.                                                                       |
| Indicador   | Porcentaje de requisitos con pruebas de límites.                                                     |
| Meta        | 100 %                                                                                                |
| Decisión    | Liberación pendiente hasta verificar la corrección.                                                  |

Preparación para una evaluación formal

|          Criterio          |   Estado  |                                      Justificación                                      |
|:--------------------------:|:---------:|:---------------------------------------------------------------------------------------:|
| Proceso definido           | Parcial   | Se cuenta con actividades y criterios, falta consolidar la ficha versionada.            |
| Aplicación demostrada      | Parcial   | Existe evidencia del fallo inicial, falta la segunda ejecución.                         |
| Evidencia coherente        | Parcial   | Se dispone de la primera ejecución y matriz inicial.                                    |
| Preparación organizacional | Pendiente | No se ha demostrado aplicación en otros proyectos, formación ni revisión independiente. |

## Evidencias de GitHub Actions

- Primera ejecución: https://github.com/rgarciava/piloto-calidad-software/actions/runs/47008871933
- Segunda ejecución: https://github.com/rgarciava/piloto-calidad-software/actions/runs/47010709641
  
## Decisión de liberación

- [x] Las cuatro pruebas funcionales están aprobadas.
- [x] Los tres requisitos tienen trazabilidad validada.
- [x] No existen defectos de severidad alta abiertos.
- [x] Ruff no presenta hallazgos.
- [x] Las evidencias corresponden a la misma versión final.

## Conclusiones

Mediante el piloto se aplicó un proceso de aseguramiento de calidad de software utilizando GitHub, GitHub Actions, Ruff y unittest. Durante la primera ejecución se identificó un defecto en la condición de aplicación del descuento, el cual provocaba que las compras de S/ 100 no recibieran el beneficio correspondiente. Se documentó la incidencia, se identificó el requisito afectado y se planteó una corrección.

Asimismo, se establecieron mecanismos de trazabilidad, seguimiento de actividades mediante Kanban y medición de indicadores de calidad. Finalmente, se propone incorporar pruebas de valores límite como una mejora para los siguientes ciclos de desarrollo.

## Cuestionario

1. ¿Qué evidencia del piloto demuestra que se aplicó un proceso definido y qué evidencia faltaría para demostrar su adopción organizacional?

La aplicación de un proceso definido se demuestra mediante la ficha del proceso, los requisitos establecidos, el tablero Kanban, el registro de incidencias, las ejecuciones de GitHub Actions y la matriz de trazabilidad. Estas evidencias permiten comprobar que se siguieron actividades organizadas para identificar, corregir y verificar defectos.
Para demostrar su adopción organizacional, faltarían evidencias de que el proceso se utiliza en otros proyectos, registros de capacitación del personal, revisiones independientes y documentación que demuestre su aplicación continua dentro de la organización.

3. ¿Cómo se distingue la verificación del código de la validación de RQ-02 en el caso trabajado?

La verificación del código consiste en comprobar que la implementación cumple con las especificaciones técnicas mediante revisiones y pruebas automatizadas. En el caso trabajado, se utilizaron Ruff para el análisis estático y unittest para comprobar el funcionamiento de la función.
Por otro lado, la validación de RQ-02 consiste en comprobar que el programa cumple con la necesidad establecida en el requisito: aplicar un descuento de S/ 10 a las compras iguales o superiores a S/ 100. Para ello, se comprobaron los casos de S/ 100 y S/ 101, verificando que los resultados fueran S/ 90 y S/ 91, respectivamente.

3. ¿Qué decisión corresponde si las cuatro pruebas aprueban, pero falta evidencia del análisis estático de la versión final? Justificar con la regla de liberación.

Corresponde mantener la liberación pendiente, aunque las cuatro pruebas funcionales hayan sido aprobadas. Esto se debe a que la regla de liberación establece que deben cumplirse las cuatro metas: obtener un 100 % de pruebas aprobadas, validar el 100 % de los requisitos, no tener defectos de severidad alta abiertos y no presentar hallazgos de Ruff.
Si falta la evidencia del análisis estático de la versión final, no es posible confirmar que se haya cumplido completamente este criterio. Por lo tanto, se debe ejecutar nuevamente Ruff sobre la versión final, registrar sus resultados y, si se cumplen todas las condiciones, autorizar la liberación del piloto.
