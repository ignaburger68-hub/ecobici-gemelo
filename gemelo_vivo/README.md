# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 12:34 (hora de Ciudad de México).

## Último pronóstico: 14/12 12:34 a 13:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 11-15 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.89 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.88 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.85 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.84 | 18-23 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.84 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 098 (30/30) a 041 (0/28)
2. Llevar **9 bicis** de 113 (15/15) a 256 (0/21)
3. Llevar **13 bicis** de 114 (22/23) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1954 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
