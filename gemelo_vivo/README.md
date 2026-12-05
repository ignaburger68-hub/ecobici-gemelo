# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 17:27 (hora de Ciudad de México).

## Último pronóstico: 05/12 17:27 a 18:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.88** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.99 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 23 | 0.96 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.96 | 12-20 |
| 010 Reforma - Ramírez | 1 / 25 | 0.90 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 25 | 0.80 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.79 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.54 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 256 (0/19)
2. Llevar **12 bicis** de 098 (28/30) a 020 (0/21)
3. Llevar **9 bicis** de 107-108 (18/23) a 008 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1342 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
