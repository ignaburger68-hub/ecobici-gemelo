# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 19:08 (hora de Ciudad de México).

## Último pronóstico: 05/12 19:08 a 20:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 115 Roma-Dinamarca | 0 / 23 | 0.94 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.88 | 15-20 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.77 | 0.00 | 0-11 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.76 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.69 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.45 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 5 / 25 | 0.44 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (19/20) a 010 (0/25)
2. Llevar **6 bicis** de 048 (11/11) a 086 (0/15)
3. Llevar **8 bicis** de 029 (27/33) a 115 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1349 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
