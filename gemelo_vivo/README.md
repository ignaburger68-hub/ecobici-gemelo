# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 09:40 (hora de Ciudad de México).

## Último pronóstico: 24/12 09:40 a 10:40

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
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.82 | 13-15 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.69 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.55 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.54 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.53 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.50 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.47 | 12-17 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 048 (11/11) a 086 (0/17)
2. Llevar **8 bicis** de 012 (15/15) a 256 (2/23)
3. Llevar **9 bicis** de 026 (14/15) a 112 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2654 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
