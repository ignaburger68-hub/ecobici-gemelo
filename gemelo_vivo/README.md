# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 11:26 (hora de Ciudad de México).

## Último pronóstico: 30/11 11:25 a 12:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 14 | 0.96 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 56 / 57 | 0.00 | 0.94 | 51-57 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.88 | 0.00 | 2-8 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.78 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.77 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 35 | 0.77 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.71 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 107-108 (56/57) a 041 (0/31)
2. Llevar **9 bicis** de 118 (16/16) a 086 (0/15)
3. Llevar **9 bicis** de 113 (14/15) a 555 (2/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

960 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
