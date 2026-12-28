# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 14:52 (hora de Ciudad de México).

## Último pronóstico: 28/12 14:51 a 15:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 1 / 15 | 0.86 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.83 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.78 | 14-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.75 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.68 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 9 | 0.05 | 0.67 | 2-8 |
| 031 Hamburgo - Insurgentes | 30 / 33 | 0.00 | 0.65 | 25-33 |
| 026 Reforma - Versalles | 3 / 14 | 0.62 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.59 | 20-27 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.58 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (18/20) a 010 (1/25)
2. Llevar **10 bicis** de 031 (30/33) a 008 (1/15)
3. Llevar **12 bicis** de 098 (27/28) a 041 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2960 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
