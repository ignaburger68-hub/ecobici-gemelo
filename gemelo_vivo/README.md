# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 07:56 (hora de Ciudad de México).

## Último pronóstico: 04/12 07:56 a 08:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 1.00 | 0.00 | 0-0 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.95 | 0.01 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.92 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.81 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.79 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 7 / 12 | 0.00 | 0.79 | 9-12 |
| 117 Londres-Nápoles | 16 / 26 | 0.00 | 0.72 | 21-26 |
| 008 Reforma - General Prim | 1 / 14 | 0.59 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 9 / 33 | 0.53 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (16/26) a 263 (1/27)
2. Llevar **7 bicis** de 113 (7/12) a 010 (0/24)
3. Llevar **9 bicis** de 020 (13/19) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1230 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.076 |
| Persistencia 0/1 | 0.225 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
