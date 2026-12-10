# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 12:44 (hora de Ciudad de México).

## Último pronóstico: 10/12 12:44 a 13:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 119 Turín-Abraham González | 26 / 26 | 0.00 | 0.98 | 21-26 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.93 | 22-30 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.76 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.69 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.63 | 18-23 |
| 048 Independencia - Azueta | 2 / 9 | 0.60 | 0.02 | 0-6 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.56 | 12-20 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.56 | 8-14 |
| 010 Reforma - Ramírez | 4 / 25 | 0.44 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.40 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (26/26) a 555 (3/31)
2. Llevar **11 bicis** de 114 (20/23) a 256 (2/19)
3. Llevar **11 bicis** de 117 (30/30) a 010 (4/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1682 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.208 | 0.084 |
| Persistencia 0/1 | 0.208 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
