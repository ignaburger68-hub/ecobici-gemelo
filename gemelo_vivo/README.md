# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 08:55 (hora de Ciudad de México).

## Último pronóstico: 23/12 08:55 a 09:55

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
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.78 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.76 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.66 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.49 | 10-15 |
| 263 Sadi Carnot - Gómez Farias | 6 / 28 | 0.34 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 7 / 15 | 0.00 | 0.33 | 8-15 |
| 259 Tómas Alva Edison-Ponciano A | 5 / 26 | 0.28 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 17 / 30 | 0.00 | 0.26 | 20-30 |
| 270 De la República-Ponciano Arr | 8 / 33 | 0.23 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (17/30) a 256 (0/21)
2. Llevar **7 bicis** de 085 (12/15) a 086 (2/17)
3. Llevar **5 bicis** de 113 (7/15) a 041 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2580 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
