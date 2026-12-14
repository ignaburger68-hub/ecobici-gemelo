# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 15:13 (hora de Ciudad de México).

## Último pronóstico: 14/12 15:12 a 16:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 1.00 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 22 / 22 | 0.00 | 0.97 | 17-22 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.95 | 27-32 |
| 270 De la República-Ponciano Arr | 2 / 32 | 0.84 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.80 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.73 | 9-17 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.72 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 3 / 14 | 0.70 | 0.01 | 1-8 |
| 048 Independencia - Azueta | 6 / 8 | 0.09 | 0.70 | 2-8 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 029 (32/32) a 270 (2/32)
2. Llevar **11 bicis** de 112 (22/22) a 008 (0/17)
3. Llevar **8 bicis** de 260 (16/19) a 020 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1965 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
