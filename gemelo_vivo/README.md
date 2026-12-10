# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 14:41 (hora de Ciudad de México).

## Último pronóstico: 10/12 14:41 a 15:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 8 | 0.99 | 0.02 | 0-4 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.97 | 7-14 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 14-20 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.95 | 10-18 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.91 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 22 / 25 | 0.00 | 0.72 | 17-25 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.70 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 7 / 12 | 0.01 | 0.57 | 5-12 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.55 | 0.00 | 1-10 |
| 031 Hamburgo - Insurgentes | 31 / 34 | 0.00 | 0.54 | 23-33 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (20/20) a 263 (1/28)
2. Llevar **6 bicis** de 026 (14/14) a 048 (0/8)
3. Llevar **11 bicis** de 119 (22/25) a 010 (6/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1690 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
