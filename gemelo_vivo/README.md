# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 12:42 (hora de Ciudad de México).

## Último pronóstico: 17/12 12:42 a 13:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.92 | 24-32 |
| 010 Reforma - Ramírez | 2 / 26 | 0.91 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.84 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.82 | 0.01 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.80 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.80 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (33/33) a 010 (2/26)
2. Llevar **8 bicis** de 113 (13/14) a 270 (0/31)
3. Llevar **12 bicis** de 119 (23/27) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2168 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
