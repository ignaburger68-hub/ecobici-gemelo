# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 10:22 (hora de Ciudad de México).

## Último pronóstico: 24/12 10:22 a 11:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.69 | 28-33 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.60 | 5-11 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.54 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.41 | 9-15 |
| 119 Turín-Abraham González | 2 / 29 | 0.40 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.29 | 8-15 |
| 116 Londres-Roma | 3 / 23 | 0.24 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 12 / 17 | 0.00 | 0.06 | 9-15 |
| 010 Reforma - Ramírez | 8 / 27 | 0.06 | 0.00 | 2-11 |
| 026 Reforma - Versalles | 5 / 15 | 0.06 | 0.01 | 2-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (32/33) a 112 (3/23)
2. Llevar **4 bicis** de 048 (9/11) a 119 (2/29)
3. Llevar **6 bicis** de 113 (12/15) a 116 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2657 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.178 | 0.095 |
| Persistencia 0/1 | 0.178 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
