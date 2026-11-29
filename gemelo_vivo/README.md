# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 17:11 (hora de Ciudad de México).

## Último pronóstico: 29/11 17:11 a 18:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.82 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.81 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 30 | 0.80 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.80 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 17 | 0.76 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.73 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.71 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 19 | 0.70 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.60 | 10-17 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 259 (21/23) a 010 (0/24)
2. Llevar **13 bicis** de 098 (25/27) a 031 (2/30)
3. Llevar **8 bicis** de 260 (17/18) a 020 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

913 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
