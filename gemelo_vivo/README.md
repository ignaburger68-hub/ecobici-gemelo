# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 21:21 (hora de Ciudad de México).

## Último pronóstico: 25/12 21:21 a 22:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.69 | 17-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.57 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 14 | 0.32 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 2 / 14 | 0.27 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.18 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.17 | 7-12 |
| 048 Independencia - Azueta | 2 / 9 | 0.17 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.14 | 0.00 | 1-5 |
| 010 Reforma - Ramírez | 4 / 25 | 0.11 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (18/20) a 114 (0/23)
2. Llevar **4 bicis** de 085 (9/12) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2774 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
