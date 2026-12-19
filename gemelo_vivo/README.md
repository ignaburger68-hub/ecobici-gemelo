# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 20:08 (hora de Ciudad de México).

## Último pronóstico: 18/12 20:08 a 21:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.7 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.97 | 22-31 |
| 041 Reforma - Av. de la Repúblic | 28 / 30 | 0.00 | 0.87 | 24-30 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.86 | 24-27 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.82 | 7-10 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.76 | 11-15 |
| 114 Lucerna-Abraham González | 17 / 18 | 0.00 | 0.64 | 13-18 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (30/30) a 115 (0/22)
2. Llevar **16 bicis** de 029 (31/31) a 010 (0/22)
3. Llevar **11 bicis** de 041 (28/30) a 112 (4/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2271 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.191 | 0.107 |
| Persistencia | 0.189 | 0.097 |
| Persistencia 0/1 | 0.189 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
