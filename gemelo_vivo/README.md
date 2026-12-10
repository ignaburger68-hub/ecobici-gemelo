# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 14:27 (hora de Ciudad de México).

## Último pronóstico: 10/12 14:26 a 15:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 7-14 |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 11-18 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.95 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 28 | 0.82 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.79 | 24-33 |
| 119 Turín-Abraham González | 23 / 26 | 0.00 | 0.77 | 20-26 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.77 | 14-20 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.50 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (14/14) a 048 (0/9)
2. Llevar **14 bicis** de 119 (23/26) a 041 (1/31)
3. Llevar **9 bicis** de 118 (19/19) a 085 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1689 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
