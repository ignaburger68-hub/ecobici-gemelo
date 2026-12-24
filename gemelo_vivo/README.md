# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 10:08 (hora de Ciudad de México).

## Último pronóstico: 24/12 10:08 a 11:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 0.98 | 28-33 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.71 | 12-15 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.51 | 10-15 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.42 | 6-11 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.27 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 14 / 17 | 0.00 | 0.24 | 11-17 |
| 119 Turín-Abraham González | 3 / 29 | 0.22 | 0.00 | 1-8 |
| 116 Londres-Roma | 3 / 23 | 0.17 | 0.00 | 2-9 |
| 085 Rosas Moreno - Sullivan | 9 / 14 | 0.00 | 0.08 | 6-13 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.05 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (33/33) a 112 (3/23)
2. Llevar **8 bicis** de 113 (13/15) a 119 (3/29)
3. Llevar **6 bicis** de 012 (13/15) a 116 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2656 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
