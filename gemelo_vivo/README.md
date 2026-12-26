# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 21:35 (hora de Ciudad de México).

## Último pronóstico: 25/12 21:35 a 22:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.27 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 14 | 0.27 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 2 / 14 | 0.20 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.19 | 7-12 |
| 048 Independencia - Azueta | 2 / 9 | 0.15 | 0.00 | 1-5 |
| 010 Reforma - Ramírez | 4 / 25 | 0.08 | 0.00 | 1-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.05 | 0.00 | 2-9 |
| 008 Reforma - General Prim | 3 / 16 | 0.04 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (20/20) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2775 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
