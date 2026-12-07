# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 20:04 (hora de Ciudad de México).

## Último pronóstico: 06/12 20:04 a 21:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 27 | 0.76 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.76 | 23-31 |
| 117 Londres-Nápoles | 1 / 27 | 0.69 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.60 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.59 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 12 / 15 | 0.01 | 0.46 | 8-15 |
| 115 Roma-Dinamarca | 3 / 24 | 0.45 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 2 / 11 | 0.43 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (30/31) a 008 (0/16)
2. Llevar **10 bicis** de 113 (15/15) a 010 (1/27)
3. Llevar **6 bicis** de 026 (12/15) a 031 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1425 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
