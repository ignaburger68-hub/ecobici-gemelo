# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 13:08 (hora de Ciudad de México).

## Último pronóstico: 16/12 13:08 a 14:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.86 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 23 | 0.84 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.74 | 11-19 |
| 026 Reforma - Versalles | 1 / 12 | 0.74 | 0.01 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.69 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.57 | 14-20 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.54 | 19-27 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.53 | 14-22 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (18/19) a 041 (0/26)
2. Llevar **10 bicis** de 116 (19/22) a 010 (1/23)
3. Llevar **10 bicis** de 114 (18/20) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2098 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
