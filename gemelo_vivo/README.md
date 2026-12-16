# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 10:31 (hora de Ciudad de México).

## Último pronóstico: 16/12 10:31 a 11:31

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
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.96 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.84 | 28-31 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.82 | 20-24 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.81 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.74 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.64 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 24 / 29 | 0.00 | 0.64 | 25-29 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (20/20) a 270 (1/30)
2. Llevar **7 bicis** de 113 (10/10) a 003 (0/30)
3. Llevar **15 bicis** de 117 (24/29) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2087 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
