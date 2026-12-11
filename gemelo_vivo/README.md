# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 16:10 (hora de Ciudad de México).

## Último pronóstico: 11/12 16:10 a 17:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 14-21 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.96 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 0 / 13 | 0.96 | 0.02 | 1-9 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.88 | 24-29 |
| 112 Av. Morelos-Abraham González | 19 / 23 | 0.00 | 0.73 | 17-23 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.73 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.66 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 7 / 8 | 0.18 | 0.66 | 1-8 |
| 086 Sullivan-Insurgentes | 3 / 11 | 0.40 | 0.62 | 5-11 |
| 003 Reforma - Insurgentes | 4 / 30 | 0.61 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (21/21) a 085 (0/15)
2. Llevar **12 bicis** de 098 (28/29) a 020 (2/22)
3. Llevar **13 bicis** de 112 (19/23) a 003 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1767 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
