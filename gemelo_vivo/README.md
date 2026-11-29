# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/11/2026 20:18 (hora de Ciudad de México).

## Último pronóstico: 28/11 20:18 a 21:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.2 °C** · lluvia 1.0 mm/h · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.58** y las **devoluciones por 0.70** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | moderada (1-4 mm/h) | 0.797 | 0.897 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 3 | 1.00 | 0.00 | 0-0 |
| 008 Reforma - General Prim | 0 / 5 | 1.00 | 0.00 | 0-0 |
| 003 Reforma - Insurgentes | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 1 | 1.00 | 0.00 | 0-0 |
| 270 De la República-Ponciano Arr | 0 / 3 | 0.91 | 0.82 | 2-3 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.73 | 14-20 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.64 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.60 | 27-30 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.57 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.26 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (19/20) a 012 (1/13)
2. Llevar **5 bicis** de 098 (29/30) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

854 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
