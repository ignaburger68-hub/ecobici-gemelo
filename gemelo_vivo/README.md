# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 19:04 (hora de Ciudad de México).

## Último pronóstico: 29/11 19:04 a 20:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 17 | 0.97 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 0 / 18 | 0.95 | 0.01 | 1-11 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.87 | 11-14 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.75 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.64 | 0.01 | 2-17 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.35 | 4-10 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.34 | 23-33 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.34 | 0.01 | 0-6 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.29 | 8-12 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (13/14) a 008 (0/17)
2. Llevar **6 bicis** de 029 (28/33) a 115 (0/18)
3. Llevar **4 bicis** de 260 (9/17) a 086 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

921 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
