# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 06:27 (hora de Ciudad de México).

## Último pronóstico: 16/12 06:27 a 07:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.9 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 12-13 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.98 | 25-29 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.97 | 0.00 | 1-9 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.97 | 15-30 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.00 | 0.60 | 7-11 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.56 | 26-30 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.50 | 23-29 |
| 115 Roma-Dinamarca | 1 / 25 | 0.41 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (13/13) a 008 (0/17)
2. Llevar **9 bicis** de 012 (13/13) a 041 (3/27)
3. Llevar **9 bicis** de 555 (33/33) a 114 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2072 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
