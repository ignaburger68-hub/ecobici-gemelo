# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 19:33 (hora de Ciudad de México).

## Último pronóstico: 29/11 19:33 a 20:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.97 | 0.00 | 0-9 |
| 115 Roma-Dinamarca | 1 / 19 | 0.73 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.72 | 10-14 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.59 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.44 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 4 / 24 | 0.38 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.37 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 6 / 31 | 0.21 | 0.00 | 1-12 |
| 026 Reforma - Versalles | 4 / 13 | 0.21 | 0.02 | 1-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/14) a 041 (0/28)
2. Llevar **9 bicis** de 107-108 (55/58) a 008 (0/17)
3. Llevar **7 bicis** de 029 (25/32) a 115 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

923 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
