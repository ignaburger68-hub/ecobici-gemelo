# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 10:35 (hora de Ciudad de México).

## Último pronóstico: 08/12 10:34 a 11:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 1.00 | 29-34 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 0.96 | 26-31 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.96 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.94 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.89 | 19-23 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 116 (21/21) a 270 (1/31)
2. Llevar **19 bicis** de 031 (34/34) a 041 (1/31)
3. Llevar **11 bicis** de 118 (17/17) a 256 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1529 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
