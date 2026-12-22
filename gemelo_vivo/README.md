# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 16:15 (hora de Ciudad de México).

## Último pronóstico: 22/12 16:15 a 17:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.2 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 20 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.06 | 0.98 | 2-8 |
| 008 Reforma - General Prim | 1 / 14 | 0.92 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 22 | 0.91 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 13 | 0.90 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.88 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.73 | 10-16 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.01 | 0.63 | 6-14 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (13/16) a 115 (0/20)
2. Llevar **7 bicis** de 048 (9/9) a 041 (0/31)
3. Llevar **9 bicis** de 260 (11/18) a 010 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2539 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
