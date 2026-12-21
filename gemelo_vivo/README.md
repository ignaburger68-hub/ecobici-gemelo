# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 14:13 (hora de Ciudad de México).

## Último pronóstico: 21/12 14:13 a 15:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.97 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 10 | 0.94 | 0.04 | 0-7 |
| 113 General Prim-Versalles | 11 / 12 | 0.01 | 0.79 | 5-12 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.71 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 2 / 16 | 0.65 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.65 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.59 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (11/12) a 010 (0/26)
2. Llevar **13 bicis** de 117 (20/30) a 041 (0/32)
3. Llevar **11 bicis** de 107-108 (27/58) a 003 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2460 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
