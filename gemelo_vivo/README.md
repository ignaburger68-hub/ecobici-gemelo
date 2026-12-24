# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 09:11 (hora de Ciudad de México).

## Último pronóstico: 24/12 09:11 a 10:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.71 | 13-17 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.69 | 11-15 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.56 | 9-14 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.50 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.38 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.30 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 9 / 14 | 0.00 | 0.19 | 7-14 |
| 117 Londres-Nápoles | 19 / 30 | 0.00 | 0.18 | 20-29 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 048 (11/11) a 086 (0/17)
2. Llevar **9 bicis** de 008 (15/17) a 003 (2/29)
3. Llevar **7 bicis** de 026 (14/15) a 256 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2652 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
