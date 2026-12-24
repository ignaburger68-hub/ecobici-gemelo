# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 21:35 (hora de Ciudad de México).

## Último pronóstico: 23/12 21:35 a 22:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 9-11 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 0.99 | 29-31 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.97 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.90 | 31-34 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.71 | 15-19 |
| 113 General Prim-Versalles | 1 / 15 | 0.65 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.46 | 12-16 |
| 270 De la República-Ponciano Arr | 26 / 31 | 0.00 | 0.22 | 23-30 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 041 (31/31) a 256 (0/23)
2. Llevar **11 bicis** de 086 (17/17) a 113 (1/15)
3. Llevar **9 bicis** de 048 (11/11) a 031 (9/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2633 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.180 | 0.096 |
| Persistencia 0/1 | 0.180 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
