# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 21:50 (hora de Ciudad de México).

## Último pronóstico: 25/12 21:49 a 22:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.74 | 17-20 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.53 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 24 | 0.36 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 14 | 0.34 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.23 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.22 | 0.00 | 1-7 |
| 113 General Prim-Versalles | 2 / 14 | 0.20 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 8 / 12 | 0.00 | 0.07 | 6-11 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.06 | 0.00 | 1-6 |
| 048 Independencia - Azueta | 3 / 9 | 0.04 | 0.01 | 2-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (19/20) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2776 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
