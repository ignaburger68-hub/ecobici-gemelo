# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 16:07 (hora de Ciudad de México).

## Último pronóstico: 24/12 16:07 a 17:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 1.00 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.96 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 10 | 0.96 | 0.02 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.95 | 27-34 |
| 116 Londres-Roma | 1 / 22 | 0.91 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.91 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.82 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.80 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 28 | 0.80 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (15/15) a 118 (1/18)
2. Llevar **13 bicis** de 555 (34/34) a 116 (1/22)
3. Llevar **8 bicis** de 450 (28/30) a 026 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2681 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
