# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 13:26 (hora de Ciudad de México).

## Último pronóstico: 08/12 13:26 a 14:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 24-30 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.97 | 0.00 | 1-12 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.97 | 17-23 |
| 048 Independencia - Azueta | 10 / 11 | 0.02 | 0.84 | 4-11 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.81 | 7-13 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.75 | 13-20 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.75 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (30/30) a 041 (0/31)
2. Llevar **11 bicis** de 114 (23/23) a 256 (0/20)
3. Llevar **9 bicis** de 116 (18/20) a 270 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1541 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
