# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 07:59 (hora de Ciudad de México).

## Último pronóstico: 10/12 07:59 a 08:59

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
| 260 Av. Juárez-Balderas | 0 / 16 | 1.00 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 3-13 |
| 116 Londres-Roma | 0 / 8 | 0.73 | 0.94 | 8-8 |
| 119 Turín-Abraham González | 0 / 15 | 0.90 | 0.11 | 4-15 |
| 118 Liverpool-Dinamarca | 13 / 18 | 0.00 | 0.89 | 15-18 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.63 | 0.01 | 0-7 |
| 086 Sullivan-Insurgentes | 5 / 14 | 0.61 | 0.05 | 0-7 |
| 113 General Prim-Versalles | 7 / 15 | 0.00 | 0.59 | 10-15 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.57 | 2-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (13/18) a 041 (0/30)
2. Llevar **12 bicis** de 117 (14/30) a 260 (0/16)
3. Llevar **6 bicis** de 113 (7/15) a 256 (10/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1662 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
