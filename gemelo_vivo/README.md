# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 14:21 (hora de Ciudad de México).

## Último pronóstico: 16/12 14:20 a 15:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 11 / 11 | 0.03 | 0.97 | 3-11 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.94 | 18-23 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.83 | 13-19 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.72 | 14-22 |
| 026 Reforma - Versalles | 1 / 14 | 0.62 | 0.02 | 0-8 |
| 085 Rosas Moreno - Sullivan | 10 / 15 | 0.01 | 0.39 | 5-14 |
| 119 Turín-Abraham González | 20 / 29 | 0.00 | 0.37 | 19-28 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.35 | 23-31 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/30) a 263 (0/29)
2. Llevar **14 bicis** de 116 (22/23) a 041 (6/32)
3. Llevar **9 bicis** de 118 (17/19) a 256 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2103 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
