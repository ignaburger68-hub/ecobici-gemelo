# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 07:45 (hora de Ciudad de México).

## Último pronóstico: 10/12 07:45 a 08:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.98 | 3-10 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.97 | 0.00 | 2-13 |
| 116 Londres-Roma | 0 / 8 | 0.73 | 0.95 | 8-8 |
| 119 Turín-Abraham González | 0 / 15 | 0.91 | 0.11 | 4-15 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.89 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.86 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 4 / 18 | 0.75 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 8 / 18 | 0.00 | 0.49 | 10-18 |
| 008 Reforma - General Prim | 1 / 16 | 0.46 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 8 / 14 | 0.39 | 0.14 | 0-10 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 118 (8/18) a 041 (3/30)
2. Llevar **7 bicis** de 117 (10/31) a 012 (1/14)
3. Llevar **9 bicis** de 112 (19/22) a 260 (4/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1661 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
