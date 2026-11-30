# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 09:46 (hora de Ciudad de México).

## Último pronóstico: 30/11 09:46 a 10:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 1.00 | 23-29 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 0.99 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.95 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.94 | 0.00 | 2-9 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.85 | 12-15 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.79 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.78 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 117 (29/29) a 555 (0/34)
2. Llevar **10 bicis** de 113 (15/15) a 086 (1/14)
3. Llevar **9 bicis** de 026 (14/15) a 259 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

953 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.058 |
| Persistencia 0/1 | 0.237 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
