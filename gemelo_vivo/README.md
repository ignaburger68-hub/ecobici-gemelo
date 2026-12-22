# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 13:09 (hora de Ciudad de México).

## Último pronóstico: 22/12 13:09 a 14:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.04 | 0.99 | 3-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.85 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.84 | 7-13 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.83 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.71 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 18 | 0.68 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.67 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 10 / 13 | 0.00 | 0.66 | 8-13 |
| 026 Reforma - Versalles | 12 / 13 | 0.01 | 0.63 | 6-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 012 (13/14) a 041 (0/32)
2. Llevar **5 bicis** de 048 (9/9) a 003 (1/29)
3. Llevar **7 bicis** de 113 (10/13) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2526 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
