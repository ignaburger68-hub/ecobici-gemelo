# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 16:57 (hora de Ciudad de México).

## Último pronóstico: 29/11 16:57 a 17:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.93** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.99 | 4-10 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.98 | 20-27 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.01 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.84 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.76 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 24 | 0.74 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.72 | 10-18 |
| 107-108 Tolsa-Balderas | 55 / 56 | 0.00 | 0.71 | 50-56 |
| 115 Roma-Dinamarca | 2 / 19 | 0.64 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 098 (27/27) a 086 (0/14)
2. Llevar **6 bicis** de 048 (10/10) a 010 (2/24)
3. Llevar **9 bicis** de 107-108 (55/56) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

912 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
