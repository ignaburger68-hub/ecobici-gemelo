# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 20:46 (hora de Ciudad de México).

## Último pronóstico: 06/12 20:46 a 21:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 0 / 33 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.70 | 25-31 |
| 008 Reforma - General Prim | 2 / 15 | 0.69 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 27 | 0.65 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 17 | 0.25 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 3 / 27 | 0.20 | 0.00 | 1-6 |
| 115 Roma-Dinamarca | 5 / 23 | 0.19 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 4 / 11 | 0.12 | 0.01 | 1-6 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.11 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (30/31) a 031 (0/33)
2. Llevar **7 bicis** de 113 (15/15) a 008 (2/15)
3. Llevar **10 bicis** de 116 (16/23) a 010 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1428 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
