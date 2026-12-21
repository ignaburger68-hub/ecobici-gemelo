# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 19:00 (hora de Ciudad de México).

## Último pronóstico: 20/12 19:00 a 20:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 25-33 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.78 | 5-10 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.68 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.67 | 26-31 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.65 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 20 / 29 | 0.00 | 0.51 | 18-29 |
| 008 Reforma - General Prim | 8 / 12 | 0.02 | 0.48 | 5-12 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.47 | 15-22 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (15/15) a 256 (2/22)
2. Llevar **17 bicis** de 029 (33/33) a 255 (0/32)
3. Llevar **12 bicis** de 041 (20/29) a 263 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2409 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
