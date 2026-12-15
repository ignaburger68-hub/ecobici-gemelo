# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 17:12 (hora de Ciudad de México).

## Último pronóstico: 15/12 17:12 a 18:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 23 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.97 | 0.00 | 1-12 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.97 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.96 | 11-15 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.95 | 0.01 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.90 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.89 | 4-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (19/19) a 115 (0/22)
2. Llevar **12 bicis** de 086 (14/15) a 010 (1/23)
3. Llevar **11 bicis** de 116 (18/20) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2044 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
