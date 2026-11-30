# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 19:19 (hora de Ciudad de México).

## Último pronóstico: 29/11 19:19 a 20:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 19 | 0.95 | 0.00 | 0-9 |
| 008 Reforma - General Prim | 0 / 17 | 0.95 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.89 | 0.00 | 1-13 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.85 | 11-14 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.55 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.35 | 0.01 | 0-6 |
| 003 Reforma - Insurgentes | 4 / 31 | 0.34 | 0.00 | 1-11 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.32 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 4 / 24 | 0.32 | 0.00 | 1-8 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.26 | 21-32 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/14) a 041 (0/27)
2. Llevar **7 bicis** de 029 (28/33) a 008 (0/17)
3. Llevar **5 bicis** de 260 (10/17) a 115 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

922 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
