# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 14:55 (hora de Ciudad de México).

## Último pronóstico: 10/12 14:55 a 15:55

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
| 086 Sullivan-Insurgentes | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 14-20 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.96 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.95 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 1 / 8 | 0.85 | 0.09 | 0-7 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.73 | 16-25 |
| 026 Reforma - Versalles | 13 / 14 | 0.02 | 0.62 | 4-13 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.62 | 10-18 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.59 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (20/20) a 263 (1/28)
2. Llevar **9 bicis** de 086 (12/12) a 085 (0/15)
3. Llevar **10 bicis** de 119 (25/26) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1691 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
