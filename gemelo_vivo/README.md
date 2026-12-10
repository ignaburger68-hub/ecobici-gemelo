# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 07:16 (hora de Ciudad de México).

## Último pronóstico: 10/12 07:16 a 08:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.03 | 0.98 | 4-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.95 | 0.00 | 0-4 |
| 116 Londres-Roma | 0 / 8 | 0.94 | 0.86 | 7-8 |
| 119 Turín-Abraham González | 0 / 15 | 0.92 | 0.03 | 3-12 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.77 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.06 | 0.76 | 2-11 |
| 048 Independencia - Azueta | 8 / 9 | 0.05 | 0.59 | 2-9 |
| 260 Av. Juárez-Balderas | 7 / 17 | 0.59 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.53 | 0.00 | 1-8 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.49 | 15-24 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 012 (12/12) a 041 (1/29)
2. Llevar **5 bicis** de 118 (6/18) a 260 (7/17)
3. Llevar **4 bicis** de 085 (12/13) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1659 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.210 | 0.083 |
| Persistencia 0/1 | 0.210 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
