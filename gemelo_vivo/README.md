# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 15:47 (hora de Ciudad de México).

## Último pronóstico: 09/12 15:47 a 16:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.98 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 22 | 0.92 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 9 | 0.91 | 0.01 | 0-5 |
| 008 Reforma - General Prim | 1 / 15 | 0.90 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 2 / 26 | 0.89 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.79 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.79 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.74 | 15-23 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.70 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 25 | 0.65 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (21/23) a 270 (1/27)
2. Llevar **15 bicis** de 107-108 (31/56) a 010 (2/22)
3. Llevar **8 bicis** de 107-108 (31/56) a 555 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1623 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
