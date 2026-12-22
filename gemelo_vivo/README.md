# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 17:13 (hora de Ciudad de México).

## Último pronóstico: 22/12 17:13 a 18:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 12-16 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.97 | 0.00 | 1-8 |
| 115 Roma-Dinamarca | 1 / 21 | 0.95 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 15 / 18 | 0.00 | 0.92 | 16-18 |
| 010 Reforma - Ramírez | 2 / 24 | 0.91 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.77 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.74 | 4-9 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.64 | 20-27 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.01 | 0.61 | 5-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (16/16) a 115 (1/21)
2. Llevar **12 bicis** de 260 (15/18) a 010 (2/24)
3. Llevar **13 bicis** de 119 (25/27) a 255 (0/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2543 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
