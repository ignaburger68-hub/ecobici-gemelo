# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 10:46 (hora de Ciudad de México).

## Último pronóstico: 04/12 10:46 a 11:46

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
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 9-12 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.93 | 21-26 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.82 | 19-24 |
| 112 Av. Morelos-Abraham González | 18 / 20 | 0.00 | 0.58 | 15-20 |
| 107-108 Tolsa-Balderas | 1 / 22 | 0.56 | 0.00 | 2-11 |
| 255 José Rosas Moreno-Guillermo  | 1 / 30 | 0.47 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (18/18) a 263 (0/26)
2. Llevar **17 bicis** de 117 (25/26) a 255 (1/30)
3. Llevar **9 bicis** de 114 (17/17) a 107-108 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1242 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
