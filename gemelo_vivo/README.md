# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 10:18 (hora de Ciudad de México).

## Último pronóstico: 04/12 10:17 a 11:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.97 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.83 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.80 | 20-24 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.79 | 3-9 |
| 117 Londres-Nápoles | 22 / 26 | 0.00 | 0.75 | 21-26 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.52 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 114 (17/17) a 085 (0/13)
2. Llevar **12 bicis** de 116 (18/18) a 041 (1/29)
3. Llevar **8 bicis** de 113 (11/11) a 107-108 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1240 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.224 | 0.076 |
| Persistencia 0/1 | 0.224 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
