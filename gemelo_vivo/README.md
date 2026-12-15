# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 10:03 (hora de Ciudad de México).

## Último pronóstico: 15/12 10:02 a 11:02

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.99 | 24-29 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.84 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.81 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 37 | 0.00 | 0.81 | 33-37 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.79 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (28/29) a 256 (0/22)
2. Llevar **11 bicis** de 113 (14/14) a 041 (0/27)
3. Llevar **20 bicis** de 031 (34/37) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2014 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
