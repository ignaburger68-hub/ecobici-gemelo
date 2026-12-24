# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 08:57 (hora de Ciudad de México).

## Último pronóstico: 24/12 08:57 a 09:57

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
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 8-11 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.86 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.79 | 14-17 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.62 | 11-15 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.58 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.49 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.38 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 17 / 25 | 0.00 | 0.28 | 17-25 |
| 113 General Prim-Versalles | 7 / 15 | 0.00 | 0.19 | 7-15 |
| 020 Reforma- Río Támesis | 4 / 22 | 0.16 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 008 (15/17) a 086 (1/17)
2. Llevar **6 bicis** de 048 (11/11) a 003 (2/29)
3. Llevar **6 bicis** de 012 (13/15) a 256 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2651 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
