# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 08:11 (hora de Ciudad de México).

## Último pronóstico: 09/12 08:11 a 09:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 1.00 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 14 / 16 | 0.00 | 0.97 | 13-16 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.93 | 9-12 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.92 | 0.03 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 7 / 27 | 0.92 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.87 | 0.00 | 1-12 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.81 | 0.00 | 3-11 |
| 270 De la República-Ponciano Arr | 7 / 29 | 0.79 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.74 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.74 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (19/28) a 555 (0/29)
2. Llevar **13 bicis** de 118 (14/16) a 450 (7/27)
3. Llevar **9 bicis** de 026 (11/12) a 270 (7/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1591 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
