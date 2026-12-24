# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 24/12 17:18 a 18:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 0 / 28 | 0.99 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 1 / 29 | 0.89 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 35 | 0.82 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.80 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.79 | 9-15 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.76 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 23 | 0.75 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 3 / 24 | 0.56 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (14/15) a 026 (0/14)
2. Llevar **15 bicis** de 450 (25/30) a 010 (0/26)
3. Llevar **12 bicis** de 107-108 (19/55) a 031 (2/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2686 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
