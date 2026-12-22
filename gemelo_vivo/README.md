# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 15:32 (hora de Ciudad de México).

## Último pronóstico: 22/12 15:32 a 16:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.1 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 13 | 1.00 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.98 | 10-16 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.96 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.94 | 10-18 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.81 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.78 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 15 / 18 | 0.00 | 0.70 | 11-18 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.64 | 21-28 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.52 | 7-13 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 115 (0/22)
2. Llevar **8 bicis** de 260 (15/18) a 008 (0/13)
3. Llevar **13 bicis** de 119 (26/28) a 003 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2536 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
