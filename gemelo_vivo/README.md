# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 23/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.92 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 5 / 14 | 0.67 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 9 / 32 | 0.67 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.64 | 11-15 |
| 085 Rosas Moreno - Sullivan | 6 / 14 | 0.53 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 3 / 27 | 0.52 | 0.00 | 0-9 |
| 450 Ramos Arizpe- Av México Teno | 8 / 30 | 0.49 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 8 / 28 | 0.47 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 4 / 11 | 0.35 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (11/15) a 086 (0/17)
2. Llevar **16 bicis** de 255 (28/35) a 256 (3/22)
3. Llevar **12 bicis** de 029 (21/33) a 270 (9/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2577 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.108 |
| Persistencia | 0.182 | 0.096 |
| Persistencia 0/1 | 0.182 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
