# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 11:49 (hora de Ciudad de México).

## Último pronóstico: 24/12 11:49 a 12:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 0.97 | 29-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.96 | 6-11 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.73 | 11-15 |
| 010 Reforma - Ramírez | 2 / 26 | 0.53 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.47 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.41 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.38 | 10-15 |
| 119 Turín-Abraham González | 3 / 29 | 0.30 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.25 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 4 / 15 | 0.16 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (33/33) a 010 (2/26)
2. Llevar **5 bicis** de 048 (11/11) a 260 (2/21)
3. Llevar **7 bicis** de 012 (14/15) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2663 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
