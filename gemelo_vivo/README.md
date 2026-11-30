# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 20:30 (hora de Ciudad de México).

## Último pronóstico: 29/11 20:30 a 21:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 115 Roma-Dinamarca | 0 / 19 | 0.97 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.58 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.56 | 0.00 | 0-8 |
| 008 Reforma - General Prim | 3 / 17 | 0.41 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 24 | 0.34 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.31 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 5 / 30 | 0.16 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.12 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (13/13) a 115 (0/19)
2. Llevar **9 bicis** de 113 (14/14) a 041 (3/28)
3. Llevar **6 bicis** de 107-108 (53/59) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

927 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
