# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 21:33 (hora de Ciudad de México).

## Último pronóstico: 18/12 21:33 a 22:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 114 Lucerna-Abraham González | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 026 Reforma - Versalles | 0 / 11 | 0.98 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.97 | 7-10 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.00 | 0.93 | 9-14 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.90 | 16-20 |
| 041 Reforma - Av. de la Repúblic | 29 / 30 | 0.00 | 0.90 | 26-30 |
| 008 Reforma - General Prim | 1 / 15 | 0.77 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (18/20) a 115 (3/22)
2. Llevar **8 bicis** de 048 (9/10) a 026 (0/11)
3. Llevar **11 bicis** de 098 (27/27) a 010 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2277 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
