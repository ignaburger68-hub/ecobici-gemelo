# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 06:40 (hora de Ciudad de México).

## Último pronóstico: 30/11 06:40 a 07:40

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
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.96 | 0.01 | 2-11 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.90 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.85 | 11-13 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.70 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 5 / 28 | 0.68 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.41 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 8 / 19 | 0.00 | 0.28 | 11-19 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.28 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.01 | 0.26 | 5-12 |
| 117 Londres-Nápoles | 2 / 28 | 0.21 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (12/13) a 086 (2/14)
2. Llevar **7 bicis** de 118 (8/19) a 555 (5/28)
3. Llevar **4 bicis** de 085 (9/12) a 114 (2/22)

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
