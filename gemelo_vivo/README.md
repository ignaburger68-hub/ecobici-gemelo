# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 17:26 (hora de Ciudad de México).

## Último pronóstico: 15/12 17:26 a 18:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.99 | 14-21 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 8 | 0.03 | 0.99 | 3-8 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.98 | 15-19 |
| 026 Reforma - Versalles | 0 / 11 | 0.97 | 0.01 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.94 | 0.00 | 1-9 |
| 555 Ribera de San Cosme - Insurg | 26 / 29 | 0.00 | 0.91 | 23-29 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.90 | 9-15 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (17/19) a 010 (0/23)
2. Llevar **15 bicis** de 555 (26/29) a 115 (2/22)
3. Llevar **12 bicis** de 116 (21/21) a 020 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2045 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
