# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 21:04 (hora de Ciudad de México).

## Último pronóstico: 28/12 21:04 a 22:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 113 General Prim-Versalles | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.98 | 14-17 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.92 | 19-21 |
| 010 Reforma - Ramírez | 1 / 27 | 0.82 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.79 | 13-17 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.75 | 28-31 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.71 | 12-15 |
| 003 Reforma - Insurgentes | 28 / 31 | 0.00 | 0.45 | 24-31 |
| 112 Av. Morelos-Abraham González | 19 / 22 | 0.00 | 0.40 | 17-22 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (18/21) a 010 (1/27)
2. Llevar **11 bicis** de 029 (34/34) a 113 (0/15)
3. Llevar **10 bicis** de 086 (15/17) a 107-108 (19/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2986 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
