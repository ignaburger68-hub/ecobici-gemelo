# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 13:51 (hora de Ciudad de México).

## Último pronóstico: 02/12 13:51 a 14:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 14 | 1.00 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.02 | 0-6 |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.01 | 0-4 |
| 008 Reforma - General Prim | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.96 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.95 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.91 | 0.90 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.88 | 9-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.88 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 0.87 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/14) a 256 (1/18)
2. Llevar **7 bicis** de 085 (11/13) a 041 (1/28)
3. Llevar **8 bicis** de 114 (15/18) a 003 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1112 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
