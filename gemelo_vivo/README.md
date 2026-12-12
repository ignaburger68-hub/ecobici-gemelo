# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 18:46 (hora de Ciudad de México).

## Último pronóstico: 11/12 18:46 a 19:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 30-34 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.02 | 0.97 | 5-12 |
| 112 Av. Morelos-Abraham González | 23 / 23 | 0.00 | 0.97 | 17-23 |
| 048 Independencia - Azueta | 7 / 8 | 0.01 | 0.95 | 5-8 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.95 | 17-21 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.94 | 16-21 |
| 115 Roma-Dinamarca | 1 / 20 | 0.92 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.89 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.88 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.88 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (34/34) a 115 (1/20)
2. Llevar **14 bicis** de 260 (20/21) a 114 (1/22)
3. Llevar **10 bicis** de 256 (20/21) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1778 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
