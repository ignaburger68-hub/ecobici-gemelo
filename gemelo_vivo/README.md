# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 15:31 (hora de Ciudad de México).

## Último pronóstico: 29/11 15:30 a 16:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 28-33 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.96 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 25 | 0.81 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.77 | 20-24 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.72 | 25-31 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 115 (0/19)
2. Llevar **14 bicis** de 270 (29/31) a 020 (0/22)
3. Llevar **6 bicis** de 048 (11/11) a 012 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

906 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
