# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 08:28 (hora de Ciudad de México).

## Último pronóstico: 10/12 08:28 a 09:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 14-18 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.96 | 14-15 |
| 116 Londres-Roma | 0 / 8 | 0.78 | 0.93 | 8-8 |
| 117 Londres-Nápoles | 24 / 31 | 0.00 | 0.91 | 29-31 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.91 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.89 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 0 / 15 | 0.87 | 0.12 | 4-15 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.76 | 0.01 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 7 / 22 | 0.66 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 11 / 16 | 0.00 | 0.54 | 11-16 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (24/31) a 041 (1/31)
2. Llevar **10 bicis** de 113 (11/15) a 086 (4/15)
3. Llevar **13 bicis** de 118 (18/18) a 256 (7/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1664 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
