# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 20:05 (hora de Ciudad de México).

## Último pronóstico: 22/12 20:05 a 21:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 1.00 | 13-17 |
| 118 Liverpool-Dinamarca | 0 / 17 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.97 | 28-36 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.77 | 20-26 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.76 | 22-26 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.71 | 23-33 |
| 260 Av. Juárez-Balderas | 15 / 21 | 0.00 | 0.58 | 14-21 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.43 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (17/17) a 118 (0/17)
2. Llevar **14 bicis** de 031 (36/36) a 010 (0/22)
3. Llevar **7 bicis** de 048 (9/9) a 114 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2555 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.108 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
