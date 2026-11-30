# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 12:08 (hora de Ciudad de México).

## Último pronóstico: 30/11 12:08 a 13:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 1.00 | 0.00 | 0-1 |
| 029 Reforma - Bucareli | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 1 / 25 | 0.96 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 14 | 0.96 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.95 | 0.00 | 1-6 |
| 118 Liverpool-Dinamarca | 15 / 15 | 0.03 | 0.95 | 4-13 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.91 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.88 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 114 (22/23) a 555 (1/35)
2. Llevar **8 bicis** de 113 (14/15) a 041 (0/31)
3. Llevar **7 bicis** de 118 (15/15) a 029 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

963 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
