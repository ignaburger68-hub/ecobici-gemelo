# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 23:49 (hora de Ciudad de México).

## Último pronóstico: 21/12 22:53 a 23:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 28-32 |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.88 | 27-29 |
| 555 Ribera de San Cosme - Insurg | 27 / 30 | 0.00 | 0.88 | 27-30 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.84 | 13-16 |
| 041 Reforma - Av. de la Repúblic | 28 / 30 | 0.00 | 0.76 | 26-30 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.65 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 29 | 0.60 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 18 / 20 | 0.00 | 0.52 | 17-20 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (27/30) a 118 (0/19)
2. Llevar **14 bicis** de 041 (28/30) a 115 (0/25)
3. Llevar **8 bicis** de 450 (28/29) a 012 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2500 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.108 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
