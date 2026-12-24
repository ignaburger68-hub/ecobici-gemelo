# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 20:53 (hora de Ciudad de México).

## Último pronóstico: 23/12 20:52 a 21:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 30-34 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.99 | 26-32 |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 0.95 | 24-31 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.91 | 10-17 |
| 026 Reforma - Versalles | 2 / 15 | 0.68 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.56 | 7-11 |
| 256 Gómez Farías-Sadi Carnot | 4 / 23 | 0.53 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.27 | 10-16 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.27 | 12-19 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (20/20) a 256 (4/23)
2. Llevar **10 bicis** de 029 (34/34) a 026 (2/15)
3. Llevar **12 bicis** de 270 (32/32) a 010 (7/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2630 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.180 | 0.095 |
| Persistencia 0/1 | 0.180 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
