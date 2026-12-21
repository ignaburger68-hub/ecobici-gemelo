# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 14:43 (hora de Ciudad de México).

## Último pronóstico: 21/12 14:43 a 15:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 1 / 26 | 0.95 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 12 / 12 | 0.06 | 0.92 | 3-11 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.91 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 15 | 0.85 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.84 | 0.02 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 27 | 0.80 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 3 / 20 | 0.80 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.71 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 35 | 0.62 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 25 | 0.60 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (22/30) a 010 (1/26)
2. Llevar **12 bicis** de 117 (20/31) a 041 (1/32)
3. Llevar **10 bicis** de 107-108 (25/58) a 270 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2462 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
