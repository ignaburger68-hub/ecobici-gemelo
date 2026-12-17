# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 07:55 (hora de Ciudad de México).

## Último pronóstico: 17/12 07:55 a 08:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.06 | 0.97 | 2-10 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.95 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.87 | 12-14 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.86 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 12 / 19 | 0.00 | 0.63 | 13-19 |
| 256 Gómez Farías-Sadi Carnot | 12 / 23 | 0.43 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 9 / 31 | 0.38 | 0.00 | 0-10 |
| 259 Tómas Alva Edison-Ponciano A | 13 / 25 | 0.38 | 0.00 | 0-9 |
| 117 Londres-Nápoles | 15 / 29 | 0.00 | 0.34 | 17-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (10/14) a 086 (1/16)
2. Llevar **11 bicis** de 118 (12/19) a 085 (2/15)
3. Llevar **8 bicis** de 117 (15/29) a 012 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2148 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
