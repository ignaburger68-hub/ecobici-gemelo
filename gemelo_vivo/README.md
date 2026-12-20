# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 19:55 (hora de Ciudad de México).

## Último pronóstico: 19/12 19:55 a 20:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.93 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.92 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.91 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 3 / 32 | 0.89 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.79 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.78 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 17 | 0.73 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 2 / 34 | 0.69 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 450 (26/28) a 041 (2/28)
2. Llevar **15 bicis** de 119 (25/29) a 003 (2/31)
3. Llevar **12 bicis** de 255 (18/33) a 010 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2342 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
