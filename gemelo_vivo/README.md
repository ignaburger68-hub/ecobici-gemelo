# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 12:30 (hora de Ciudad de México).

## Último pronóstico: 10/12 12:30 a 13:30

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
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 14-20 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.93 | 22-30 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.77 | 25-33 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.76 | 19-23 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.64 | 9-14 |
| 048 Independencia - Azueta | 2 / 10 | 0.61 | 0.01 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.59 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 23 / 26 | 0.00 | 0.56 | 19-26 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.55 | 8-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.36 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (20/20) a 256 (3/19)
2. Llevar **12 bicis** de 114 (21/23) a 041 (4/31)
3. Llevar **14 bicis** de 031 (32/33) a 555 (7/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1681 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
