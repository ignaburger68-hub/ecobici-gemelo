# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 19:54 (hora de Ciudad de México).

## Último pronóstico: 18/12 19:53 a 20:53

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
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 27-31 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.98 | 14-19 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.95 | 27-30 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.91 | 22-31 |
| 115 Roma-Dinamarca | 1 / 22 | 0.84 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 26 / 30 | 0.00 | 0.72 | 24-30 |
| 026 Reforma - Versalles | 2 / 11 | 0.70 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.66 | 10-15 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (31/31) a 115 (1/22)
2. Llevar **13 bicis** de 270 (29/30) a 010 (1/22)
3. Llevar **6 bicis** de 098 (27/27) a 026 (2/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2270 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.097 |
| Persistencia 0/1 | 0.189 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
