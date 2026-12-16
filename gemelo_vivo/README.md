# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 09:48 (hora de Ciudad de México).

## Último pronóstico: 16/12 09:48 a 10:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 10 / 10 | 0.00 | 0.99 | 5-10 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.95 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.91 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.91 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.89 | 15-20 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (19/20) a 256 (0/21)
2. Llevar **7 bicis** de 113 (10/10) a 270 (0/30)
3. Llevar **9 bicis** de 115 (22/25) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2084 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
