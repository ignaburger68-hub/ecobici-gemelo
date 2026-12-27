# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 10:45 (hora de Ciudad de México).

## Último pronóstico: 27/12 10:45 a 11:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.89 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.85 | 0.00 | 0-5 |
| 116 Londres-Roma | 3 / 23 | 0.80 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.80 | 0.00 | 0-10 |
| 031 Hamburgo - Insurgentes | 2 / 35 | 0.79 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 14 | 0.73 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 17 | 0.70 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (33/35) a 020 (1/19)
2. Llevar **12 bicis** de 259 (20/25) a 041 (3/24)
3. Llevar **14 bicis** de 107-108 (26/58) a 115 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2871 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
