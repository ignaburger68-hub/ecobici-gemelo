# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 08:38 (hora de Ciudad de México).

## Último pronóstico: 04/12 08:38 a 09:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 1.00 | 10-12 |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 0.99 | 0.00 | 0-1 |
| 008 Reforma - General Prim | 0 / 15 | 0.97 | 0.01 | 1-9 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.91 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.72 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.65 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.63 | 0.01 | 0-6 |
| 116 Londres-Roma | 14 / 18 | 0.00 | 0.56 | 10-18 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.53 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (12/12) a 263 (2/27)
2. Llevar **10 bicis** de 116 (14/18) a 086 (0/15)
3. Llevar **7 bicis** de 117 (9/22) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1233 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
