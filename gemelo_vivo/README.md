# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 07:40 (hora de Ciudad de México).

## Último pronóstico: 29/11 07:39 a 08:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 0 km/h · día fin de semana

El clima multiplica los **retiros por 0.61** y las **devoluciones por 0.67** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.80 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.58 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.48 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 29 / 32 | 0.00 | 0.42 | 27-32 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.32 | 10-15 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.28 | 6-11 |
| 115 Roma-Dinamarca | 20 / 23 | 0.00 | 0.28 | 18-23 |
| 029 Reforma - Bucareli | 4 / 34 | 0.24 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 3 / 31 | 0.17 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 270 (29/32) a 041 (1/30)
2. Llevar **5 bicis** de 113 (12/15) a 085 (1/13)
3. Llevar **9 bicis** de 115 (20/23) a 029 (4/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

873 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
