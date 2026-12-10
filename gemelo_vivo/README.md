# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 14:12 (hora de Ciudad de México).

## Último pronóstico: 10/12 14:12 a 15:12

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.96 | 9-14 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.92 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.80 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.77 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 9 | 0.67 | 0.03 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 19 | 0.66 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.62 | 12-19 |
| 555 Ribera de San Cosme - Insurg | 2 / 31 | 0.57 | 0.00 | 0-9 |
| 116 Londres-Roma | 17 / 20 | 0.00 | 0.57 | 13-20 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.57 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 263 (1/28)
2. Llevar **8 bicis** de 026 (13/14) a 041 (3/31)
3. Llevar **9 bicis** de 116 (17/20) a 555 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1688 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
