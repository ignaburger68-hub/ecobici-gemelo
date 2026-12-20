# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 12:35 (hora de Ciudad de México).

## Último pronóstico: 20/12 12:35 a 13:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.02 | 0.97 | 3-9 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.96 | 8-17 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.95 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 2 / 25 | 0.89 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.83 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (18/18) a 041 (1/29)
2. Llevar **14 bicis** de 117 (27/31) a 020 (0/20)
3. Llevar **6 bicis** de 048 (9/9) a 086 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2382 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
