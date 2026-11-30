# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 06:26 (hora de Ciudad de México).

## Último pronóstico: 30/11 06:25 a 07:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**5.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 16 | 0.96 | 0.01 | 2-10 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.73 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.70 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 6 / 28 | 0.62 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.59 | 10-13 |
| 116 Londres-Roma | 2 / 20 | 0.39 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.26 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 2 / 28 | 0.24 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 4 / 10 | 0.18 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (11/13) a 086 (0/14)
2. Llevar **14 bicis** de 107-108 (37/58) a 555 (6/28)
3. Llevar **5 bicis** de 118 (6/19) a 114 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

941 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
