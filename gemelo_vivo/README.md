# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 09:25 (hora de Ciudad de México).

## Último pronóstico: 19/12 09:25 a 10:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 15-17 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 9-12 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.61 | 24-31 |
| 107-108 Tolsa-Balderas | 2 / 59 | 0.59 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.52 | 5-10 |
| 041 Reforma - Av. de la Repúblic | 24 / 29 | 0.00 | 0.48 | 20-29 |
| 008 Reforma - General Prim | 2 / 14 | 0.47 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 21 | 0.21 | 0.00 | 1-10 |
| 020 Reforma- Río Támesis | 5 / 18 | 0.19 | 0.01 | 1-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (17/17) a 107-108 (2/59)
2. Llevar **7 bicis** de 041 (24/29) a 008 (2/14)
3. Llevar **7 bicis** de 270 (29/31) a 010 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2298 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
