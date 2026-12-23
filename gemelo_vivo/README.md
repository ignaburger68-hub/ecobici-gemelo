# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 13:42 (hora de Ciudad de México).

## Último pronóstico: 23/12 13:42 a 14:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.98 | 17-22 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.96 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.62 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.55 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.48 | 0.00 | 1-8 |
| 117 Londres-Nápoles | 26 / 29 | 0.00 | 0.48 | 23-29 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.43 | 8-14 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.42 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 041 (3/30)
2. Llevar **6 bicis** de 048 (11/11) a 259 (0/26)
3. Llevar **11 bicis** de 114 (22/22) a 555 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2600 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
