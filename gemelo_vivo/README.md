# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 10:45 (hora de Ciudad de México).

## Último pronóstico: 16/12 10:45 a 11:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.98 | 28-31 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.96 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.87 | 27-30 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.73 | 0.00 | 1-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.64 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.57 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 2 / 29 | 0.52 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.48 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (27/30) a 107-108 (1/57)
2. Llevar **7 bicis** de 113 (10/10) a 086 (0/13)
3. Llevar **12 bicis** de 114 (19/19) a 450 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2088 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
