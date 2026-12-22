# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 12:41 (hora de Ciudad de México).

## Último pronóstico: 22/12 12:40 a 13:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.97 | 8-13 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.80 | 10-14 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.79 | 4-9 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.78 | 17-22 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.69 | 16-24 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.64 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (21/22) a 041 (0/32)
2. Llevar **8 bicis** de 012 (13/14) a 086 (0/15)
3. Llevar **10 bicis** de 115 (23/24) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2524 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
