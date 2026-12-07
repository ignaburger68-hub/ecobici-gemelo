# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 21:02 (hora de Ciudad de México).

## Último pronóstico: 06/12 21:02 a 22:02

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 031 Hamburgo - Insurgentes | 0 / 33 | 0.96 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.86 | 27-31 |
| 008 Reforma - General Prim | 2 / 15 | 0.54 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 2 / 27 | 0.48 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 10 | 0.17 | 0.01 | 1-6 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.13 | 17-23 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.08 | 0.00 | 1-6 |
| 115 Roma-Dinamarca | 6 / 24 | 0.04 | 0.00 | 2-9 |
| 026 Reforma - Versalles | 8 / 15 | 0.01 | 0.03 | 5-12 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (30/31) a 031 (0/33)
2. Llevar **5 bicis** de 113 (15/15) a 008 (2/15)
3. Llevar **8 bicis** de 116 (18/23) a 010 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1429 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
