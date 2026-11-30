# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 07:22 (hora de Ciudad de México).

## Último pronóstico: 30/11 07:22 a 08:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.97 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.95 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.94 | 0.00 | 3-11 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.91 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 2 / 28 | 0.91 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.85 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.65 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.63 | 0.00 | 1-9 |
| 098 Emilio Dondé-Av. Balderas | 3 / 25 | 0.42 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (17/19) a 555 (2/28)
2. Llevar **8 bicis** de 026 (12/13) a 086 (1/14)
3. Llevar **6 bicis** de 115 (7/19) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

943 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
