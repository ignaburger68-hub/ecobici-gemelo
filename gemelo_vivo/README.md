# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 09:25 (hora de Ciudad de México).

## Último pronóstico: 24/12 09:25 a 10:25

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
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.80 | 13-15 |
| 116 Londres-Roma | 1 / 23 | 0.65 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.64 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.61 | 12-15 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.58 | 11-15 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.49 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.43 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.40 | 10-14 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 048 (11/11) a 086 (0/17)
2. Llevar **9 bicis** de 026 (14/15) a 116 (1/23)
3. Llevar **8 bicis** de 113 (12/15) a 112 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2653 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
