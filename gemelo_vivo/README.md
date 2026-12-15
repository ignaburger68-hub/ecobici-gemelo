# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 08:51 (hora de Ciudad de México).

## Último pronóstico: 15/12 08:51 a 09:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 1.00 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.01 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.97 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.96 | 22-26 |
| 270 De la República-Ponciano Arr | 1 / 33 | 0.95 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.92 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.89 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.85 | 13-18 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 115 (25/26) a 555 (0/33)
2. Llevar **10 bicis** de 113 (11/15) a 086 (0/15)
3. Llevar **12 bicis** de 118 (16/18) a 270 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2009 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
