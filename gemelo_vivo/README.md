# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 06:54 (hora de Ciudad de México).

## Último pronóstico: 30/11 06:54 a 07:54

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
| 555 Ribera de San Cosme - Insurg | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.94 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 17 | 0.88 | 0.02 | 2-12 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.83 | 11-13 |
| 118 Liverpool-Dinamarca | 10 / 19 | 0.00 | 0.56 | 13-19 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.56 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.38 | 0.00 | 0-7 |
| 116 Londres-Roma | 2 / 20 | 0.35 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 3 / 28 | 0.16 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 13 / 16 | 0.02 | 0.12 | 5-13 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (10/19) a 555 (0/27)
2. Llevar **10 bicis** de 026 (12/13) a 086 (1/14)
3. Llevar **11 bicis** de 119 (20/25) a 555 (0/27)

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
