# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 16:58 (hora de Ciudad de México).

## Último pronóstico: 06/12 16:58 a 17:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.96 | 0.01 | 0-8 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.85 | 25-32 |
| 117 Londres-Nápoles | 1 / 25 | 0.74 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.66 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.54 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.51 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.41 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (20/20) a 256 (0/18)
2. Llevar **7 bicis** de 029 (31/32) a 086 (0/16)
3. Llevar **12 bicis** de 098 (24/30) a 117 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1412 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
