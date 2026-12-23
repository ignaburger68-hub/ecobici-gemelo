# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 12:43 (hora de Ciudad de México).

## Último pronóstico: 23/12 12:43 a 13:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.0 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.91 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.75 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.71 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.71 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.68 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.61 | 5-11 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.60 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.58 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.58 | 15-22 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 555 (4/32)
2. Llevar **11 bicis** de 114 (20/22) a 256 (1/21)
3. Llevar **5 bicis** de 048 (9/11) a 003 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2596 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
