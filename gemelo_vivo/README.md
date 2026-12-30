# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 13:31 (hora de Ciudad de México).

## Último pronóstico: 30/12 13:31 a 14:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 8-15 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.75 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 37 | 0.00 | 0.75 | 31-37 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.65 | 14-19 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.60 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.51 | 8-15 |
| 010 Reforma - Ramírez | 4 / 27 | 0.49 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.47 | 6-13 |
| 117 Londres-Nápoles | 28 / 31 | 0.00 | 0.40 | 23-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 031 (34/37) a 041 (2/28)
2. Llevar **7 bicis** de 113 (15/15) a 256 (0/23)
3. Llevar **7 bicis** de 118 (17/19) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3097 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
