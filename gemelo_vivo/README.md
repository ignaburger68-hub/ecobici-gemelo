# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 16:17 (hora de Ciudad de México).

## Último pronóstico: 08/12 16:17 a 17:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.01 | 0-6 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 7-13 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.97 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.96 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.95 | 15-22 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.93 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.88 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 24 | 0.80 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.79 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 26 / 29 | 0.00 | 0.51 | 23-29 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/13) a 010 (3/24)
2. Llevar **11 bicis** de 114 (23/23) a 270 (1/30)
3. Llevar **11 bicis** de 098 (26/29) a 256 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1553 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.081 |
| Persistencia 0/1 | 0.213 | 0.081 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
