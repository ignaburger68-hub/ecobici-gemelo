# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 13:34 (hora de Ciudad de México).

## Último pronóstico: 30/11 13:34 a 14:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.97 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.91 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 1 / 33 | 0.87 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.85 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.83 | 11-15 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.82 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 25 | 0.82 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.76 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.73 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.73 | 17-23 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/15) a 041 (1/31)
2. Llevar **12 bicis** de 114 (22/23) a 555 (1/35)
3. Llevar **9 bicis** de 116 (18/21) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

969 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
