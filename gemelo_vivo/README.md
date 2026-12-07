# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 22:13 (hora de Ciudad de México).

## Último pronóstico: 06/12 22:13 a 23:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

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
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 117 Londres-Nápoles | 1 / 27 | 0.59 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 16 | 0.40 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 27 | 0.38 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 24 | 0.38 | 0.00 | 0-4 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.18 | 16-22 |
| 048 Independencia - Azueta | 2 / 11 | 0.17 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 4 / 33 | 0.13 | 0.00 | 1-7 |
| 119 Turín-Abraham González | 5 / 24 | 0.05 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 029 (31/31) a 117 (1/27)
2. Llevar **8 bicis** de 113 (15/15) a 008 (2/16)
3. Llevar **9 bicis** de 116 (21/23) a 010 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1434 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
