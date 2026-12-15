# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 16:28 (hora de Ciudad de México).

## Último pronóstico: 15/12 16:28 a 17:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.95 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.95 | 11-15 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.87 | 18-26 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.86 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.86 | 4-9 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.83 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 13 | 0.71 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (12/15) a 010 (0/23)
2. Llevar **12 bicis** de 119 (25/26) a 041 (0/26)
3. Llevar **7 bicis** de 012 (12/14) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2041 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
