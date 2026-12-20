# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 10:25 (hora de Ciudad de México).

## Último pronóstico: 20/12 10:25 a 11:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.96 | 0.00 | 0-11 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.82 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.79 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.71 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.71 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.49 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.48 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.41 | 4-10 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (28/33) a 041 (0/29)
2. Llevar **16 bicis** de 107-108 (27/58) a 555 (0/32)
3. Llevar **7 bicis** de 270 (21/30) a 086 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2373 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
