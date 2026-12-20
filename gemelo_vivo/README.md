# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 13:18 (hora de Ciudad de México).

## Último pronóstico: 20/12 13:18 a 14:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 4-10 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 15 | 0.97 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.97 | 11-18 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.78 | 26-31 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.78 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.77 | 0.00 | 0-10 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.75 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (18/18) a 115 (0/24)
2. Llevar **13 bicis** de 117 (30/31) a 003 (0/31)
3. Llevar **6 bicis** de 048 (10/10) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2385 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
