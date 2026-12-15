# Resultados de testing — P3 (Riego Invernadero)

Repositorio: https://github.com/Alvaroogrcc/ISO2-2026-B2.01-Testing-P3

Resultados obtenidos con `mvn -B verify` el 2026-12-15 (JDK 27, Maven 3.10.1). Fuentes: `target/surefire-reports/TEST-*.xml` y `target/site/jacoco/jacoco.csv`.

## Informe Surefire

| Suite de pruebas | Tests | Fallos | Errores | Omitidos | Tiempo (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `riego.RiegoInvernaderoTest` | 80 | 0 | 0 | 0 | 0,647 |
| **Total** | **80** | **0** | **0** | **0** | **0,647** |

## Informe JaCoCo

| Ámbito | Instrucciones | Ramas | Líneas | Métodos |
| --- | ---: | ---: | ---: | ---: |
| **Global** | **96,59 % (85/88)** | **97,50 % (39/40)** | **94,12 % (16/17)** | **50,00 % (1/2)** |
| `riego.RiegoInvernadero` | 96,59 % (85/88) | 97,50 % (39/40) | 94,12 % (16/17) | 50,00 % (1/2) |

`mvn -B verify` finalizó correctamente con los umbrales configurados de cobertura (líneas y ramas ≥ 80 %).
