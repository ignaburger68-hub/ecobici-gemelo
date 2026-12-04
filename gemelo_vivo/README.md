# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 10:32 (hora de Ciudad de México).

## Último pronóstico: 04/12 10:32 a 11:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.96 | 15-18 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.79 | 19-24 |
| 112 Av. Morelos-Abraham González | 19 / 20 | 0.00 | 0.74 | 15-20 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.70 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 23 / 26 | 0.00 | 0.70 | 21-26 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.66 | 6-11 |
| 048 Independencia - Azueta | 7 / 9 | 0.07 | 0.55 | 2-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (17/18) a 263 (0/26)
2. Llevar **8 bicis** de 114 (17/17) a 085 (2/13)
3. Llevar **8 bicis** de 113 (11/11) a 107-108 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1241 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
