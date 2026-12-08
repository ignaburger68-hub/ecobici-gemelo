# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 16:46 (hora de Ciudad de México).

## Último pronóstico: 08/12 16:46 a 17:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.02 | 0.99 | 4-12 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.96 | 13-22 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.95 | 12-20 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.94 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 23 / 23 | 0.08 | 0.88 | 2-18 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.81 | 24-29 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.80 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 10 / 13 | 0.02 | 0.80 | 5-13 |
| 041 Reforma - Av. de la Repúblic | 5 / 31 | 0.77 | 0.00 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 23 | 0.77 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (20/20) a 112 (1/21)
2. Llevar **8 bicis** de 113 (13/13) a 041 (5/31)
3. Llevar **7 bicis** de 086 (10/13) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1555 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.081 |
| Persistencia 0/1 | 0.213 | 0.081 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
