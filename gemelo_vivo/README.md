# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 11:42 (hora de Ciudad de México).

## Último pronóstico: 16/12 11:42 a 12:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.97 | 26-33 |
| 114 Lucerna-Abraham González | 17 / 20 | 0.00 | 0.69 | 16-20 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.53 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.53 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 5 / 10 | 0.05 | 0.52 | 5-10 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 117 (29/29) a 112 (0/19)
2. Llevar **10 bicis** de 118 (17/17) a 041 (2/27)
3. Llevar **8 bicis** de 098 (31/31) a 020 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2092 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
