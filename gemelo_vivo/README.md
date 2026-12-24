# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 12:04 (hora de Ciudad de México).

## Último pronóstico: 24/12 12:04 a 13:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 0.98 | 29-33 |
| 010 Reforma - Ramírez | 2 / 26 | 0.66 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.60 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.52 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 2 / 29 | 0.44 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.42 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.37 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 4 / 35 | 0.35 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.30 | 0.00 | 1-7 |
| 026 Reforma - Versalles | 3 / 15 | 0.26 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (33/33) a 010 (2/26)
2. Llevar **6 bicis** de 012 (14/15) a 256 (2/23)
3. Llevar **4 bicis** de 048 (9/11) a 119 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2664 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
