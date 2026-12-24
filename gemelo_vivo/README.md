# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 07:46 (hora de Ciudad de México).

## Último pronóstico: 24/12 07:46 a 08:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 15 | 0.95 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 0 / 12 | 0.92 | 0.01 | 1-7 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.90 | 0.00 | 1-8 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.83 | 14-17 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.77 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.70 | 0.00 | 0-5 |
| 116 Londres-Roma | 2 / 23 | 0.25 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 7 / 10 | 0.00 | 0.16 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 7 / 29 | 0.09 | 0.00 | 1-10 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.09 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 008 (16/17) a 086 (2/17)
2. Llevar **8 bicis** de 270 (28/32) a 112 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2646 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.179 | 0.095 |
| Persistencia 0/1 | 0.179 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
