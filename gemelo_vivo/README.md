# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 08:24 (hora de Ciudad de México).

## Último pronóstico: 04/12 08:24 a 09:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 1.00 | 0.00 | 0-1 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 1.00 | 24-26 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.99 | 11-12 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.87 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.83 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.78 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 5 / 32 | 0.77 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 11 | 0.68 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 13 / 25 | 0.57 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (25/26) a 263 (1/27)
2. Llevar **11 bicis** de 113 (11/12) a 086 (1/14)
3. Llevar **11 bicis** de 098 (19/30) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1232 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.225 | 0.076 |
| Persistencia 0/1 | 0.225 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
