# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 11:59 (hora de Ciudad de México).

## Último pronóstico: 17/12 11:59 a 12:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.90 | 23-29 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.85 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (20/20) a 010 (0/26)
2. Llevar **15 bicis** de 114 (22/22) a 270 (0/31)
3. Llevar **8 bicis** de 117 (29/30) a 012 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2165 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
