# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 06:32 (hora de Ciudad de México).

## Último pronóstico: 09/12 06:31 a 07:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.01 | 1-7 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.97 | 0.19 | 4-16 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.92 | 0.00 | 4-18 |
| 116 Londres-Roma | 1 / 18 | 0.66 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.65 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.57 | 21-28 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.56 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 17 / 19 | 0.00 | 0.55 | 9-18 |
| 012 Río Lerma - Villalongín | 8 / 12 | 0.00 | 0.47 | 6-12 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 256 (17/19) a 008 (0/14)
2. Llevar **4 bicis** de 012 (8/12) a 113 (0/13)
3. Llevar **9 bicis** de 450 (27/28) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1585 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
