# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 10:51 (hora de Ciudad de México).

## Último pronóstico: 13/12 10:51 a 11:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.97 | 0.00 | 0-10 |
| 020 Reforma- Río Támesis | 2 / 16 | 0.80 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 2 / 29 | 0.79 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 3 / 25 | 0.73 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 1 / 8 | 0.70 | 0.06 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.69 | 19-25 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 259 (24/25) a 041 (0/26)
2. Llevar **13 bicis** de 555 (29/33) a 112 (0/23)
3. Llevar **12 bicis** de 270 (24/31) a 029 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1876 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
