# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 10:05 (hora de Ciudad de México).

## Último pronóstico: 09/12 10:04 a 11:04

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
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 13-17 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.99 | 0.01 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 25 / 28 | 0.00 | 0.92 | 23-28 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.89 | 0.00 | 3-11 |
| 450 Ramos Arizpe- Av México Teno | 1 / 27 | 0.83 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 28 | 0.78 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (13/13) a 256 (0/19)
2. Llevar **19 bicis** de 117 (25/28) a 263 (0/27)
3. Llevar **12 bicis** de 118 (17/17) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1599 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
