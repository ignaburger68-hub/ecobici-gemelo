# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 20:32 (hora de Ciudad de México).

## Último pronóstico: 28/11 20:32 a 21:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · lluvia 1.7 mm/h · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.57** y las **devoluciones por 0.69** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | moderada (1-4 mm/h) | 0.797 | 0.897 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 3 | 1.00 | 0.00 | 0-0 |
| 008 Reforma - General Prim | 0 / 5 | 1.00 | 0.00 | 0-0 |
| 003 Reforma - Insurgentes | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 270 De la República-Ponciano Arr | 0 / 4 | 0.89 | 0.70 | 2-4 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.78 | 15-20 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.55 | 27-30 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.35 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.25 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 19 / 23 | 0.00 | 0.19 | 14-22 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 260 (19/20) a 012 (2/13)
2. Llevar **6 bicis** de 098 (29/30) a 041 (9/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

855 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
