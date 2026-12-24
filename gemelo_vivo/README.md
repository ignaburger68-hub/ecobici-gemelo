# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 09:54 (hora de Ciudad de México).

## Último pronóstico: 24/12 09:54 a 10:54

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
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.86 | 13-15 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.77 | 12-15 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.72 | 8-11 |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.72 | 28-33 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.71 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.48 | 13-17 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.42 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.38 | 9-14 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.30 | 9-15 |
| 116 Londres-Roma | 3 / 23 | 0.23 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (14/15) a 256 (1/23)
2. Llevar **8 bicis** de 113 (13/15) a 112 (2/23)
3. Llevar **6 bicis** de 048 (9/11) a 119 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2655 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
