# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 22:04 (hora de Ciudad de México).

## Último pronóstico: 25/12 22:04 a 23:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.66 | 17-20 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.52 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 24 | 0.36 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 2 / 14 | 0.36 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.25 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.25 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 2 / 14 | 0.19 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 3 / 9 | 0.07 | 0.00 | 1-5 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.07 | 0.00 | 1-5 |
| 085 Rosas Moreno - Sullivan | 8 / 12 | 0.00 | 0.06 | 7-11 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (19/20) a 026 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2777 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.171 | 0.092 |
| Persistencia 0/1 | 0.171 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
