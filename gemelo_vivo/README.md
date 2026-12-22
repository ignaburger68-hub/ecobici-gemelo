# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 12:26 (hora de Ciudad de México).

## Último pronóstico: 22/12 12:26 a 13:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.79 | 5-9 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.78 | 0.00 | 0-6 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.70 | 17-23 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.62 | 7-13 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.52 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/13) a 041 (0/31)
2. Llevar **9 bicis** de 012 (14/14) a 086 (0/16)
3. Llevar **12 bicis** de 116 (21/23) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2523 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
