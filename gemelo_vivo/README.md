# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 09:36 (hora de Ciudad de México).

## Último pronóstico: 28/12 09:36 a 10:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 22 | 0.60 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.36 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 17 | 0.28 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.26 | 9-15 |
| 048 Independencia - Azueta | 5 / 11 | 0.03 | 0.16 | 3-10 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.10 | 0.00 | 1-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 31 | 0.00 | 0.09 | 24-30 |
| 263 Sadi Carnot - Gómez Farias | 4 / 29 | 0.08 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 6 / 15 | 0.05 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (11/15) a 086 (0/17)
2. Llevar **10 bicis** de 098 (27/31) a 112 (2/22)
3. Llevar **8 bicis** de 010 (17/27) a 256 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2938 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
