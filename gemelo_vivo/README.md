# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 10:38 (hora de Ciudad de México).

## Último pronóstico: 31/12 10:38 a 11:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 11 | 0.96 | 0.01 | 0-5 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.95 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 26 / 28 | 0.00 | 0.59 | 23-28 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.32 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 14 / 19 | 0.00 | 0.31 | 12-19 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.00 | 0.25 | 6-12 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.22 | 0.00 | 1-8 |
| 029 Reforma - Bucareli | 29 / 34 | 0.00 | 0.21 | 26-34 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 012 (15/15) a 086 (0/17)
2. Llevar **5 bicis** de 003 (26/28) a 048 (0/11)
3. Llevar **7 bicis** de 118 (14/19) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3156 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
