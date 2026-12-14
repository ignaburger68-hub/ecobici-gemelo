# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 13:03 (hora de Ciudad de México).

## Último pronóstico: 14/12 13:02 a 14:02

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
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 7-13 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 18-23 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.88 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 24 | 0.87 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.85 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.77 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 098 (30/30) a 041 (0/28)
2. Llevar **11 bicis** de 113 (15/15) a 010 (1/24)
3. Llevar **8 bicis** de 012 (13/13) a 260 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1956 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
