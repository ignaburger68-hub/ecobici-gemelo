# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 07:02 (hora de Ciudad de México).

## Último pronóstico: 19/12 07:02 a 08:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 113 General Prim-Versalles | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 041 Reforma - Av. de la Repúblic | 28 / 29 | 0.00 | 0.80 | 25-29 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.54 | 18-22 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.47 | 26-30 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.36 | 24-27 |
| 010 Reforma - Ramírez | 2 / 22 | 0.26 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.21 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 2 / 15 | 0.19 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 029 (31/31) a 113 (0/10)
2. Llevar **10 bicis** de 041 (28/29) a 010 (2/22)
3. Llevar **5 bicis** de 048 (10/10) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2288 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
