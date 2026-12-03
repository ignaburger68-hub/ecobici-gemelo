# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 15:59 (hora de Ciudad de México).

## Último pronóstico: 03/12 15:59 a 16:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 10-16 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 118 Liverpool-Dinamarca | 2 / 15 | 0.87 | 0.00 | 0-7 |
| 107-108 Tolsa-Balderas | 11 / 12 | 0.11 | 0.87 | 4-12 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.86 | 7-13 |
| 117 Londres-Nápoles | 24 / 25 | 0.01 | 0.75 | 8-22 |
| 010 Reforma - Ramírez | 3 / 20 | 0.73 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 26 / 27 | 0.00 | 0.64 | 16-26 |
| 026 Reforma - Versalles | 10 / 11 | 0.12 | 0.61 | 1-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (30/30) a 118 (2/15)
2. Llevar **11 bicis** de 086 (16/16) a 010 (3/20)
3. Llevar **11 bicis** de 098 (28/28) a 259 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1192 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.232 | 0.071 |
| Persistencia 0/1 | 0.232 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
