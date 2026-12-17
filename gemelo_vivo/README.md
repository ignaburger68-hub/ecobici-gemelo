# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 12:13 (hora de Ciudad de México).

## Último pronóstico: 17/12 12:13 a 13:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.97 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.97 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.92 | 0.00 | 0-3 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.89 | 15-20 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.88 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.85 | 9-14 |
| 010 Reforma - Ramírez | 3 / 26 | 0.83 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 116 (19/20) a 012 (0/12)
2. Llevar **17 bicis** de 029 (33/34) a 010 (3/26)
3. Llevar **8 bicis** de 113 (13/14) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2166 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
