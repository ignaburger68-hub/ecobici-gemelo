# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 13:25 (hora de Ciudad de México).

## Último pronóstico: 09/12 13:25 a 14:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 048 Independencia - Azueta | 0 / 8 | 0.97 | 0.07 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.79 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.63 | 5-11 |
| 086 Sullivan-Insurgentes | 2 / 10 | 0.62 | 0.11 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.58 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.41 | 16-23 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.41 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 5 / 22 | 0.35 | 0.00 | 2-12 |
| 260 Av. Juárez-Balderas | 6 / 19 | 0.34 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/13) a 041 (3/29)
2. Llevar **4 bicis** de 026 (9/11) a 048 (0/8)
3. Llevar **10 bicis** de 114 (20/23) a 263 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1613 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
