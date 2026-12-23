# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 08:41 (hora de Ciudad de México).

## Último pronóstico: 23/12 08:41 a 09:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.91 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.83 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.61 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 6 / 29 | 0.39 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 9 / 33 | 0.28 | 0.00 | 0-9 |
| 450 Ramos Arizpe- Av México Teno | 5 / 31 | 0.25 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 11 / 15 | 0.00 | 0.23 | 7-15 |
| 048 Independencia - Azueta | 5 / 11 | 0.21 | 0.02 | 1-8 |
| 113 General Prim-Versalles | 5 / 15 | 0.00 | 0.17 | 6-15 |
| 010 Reforma - Ramírez | 5 / 27 | 0.17 | 0.00 | 1-12 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 117 (16/30) a 086 (1/17)
2. Llevar **6 bicis** de 085 (11/15) a 256 (2/22)
3. Llevar **12 bicis** de 255 (28/35) a 041 (3/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2579 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
