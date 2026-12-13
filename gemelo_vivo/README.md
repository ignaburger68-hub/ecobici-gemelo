# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 20:38 (hora de Ciudad de México).

## Último pronóstico: 12/12 20:38 a 21:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 6-9 |
| 116 Londres-Roma | 17 / 19 | 0.00 | 0.67 | 16-19 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.65 | 0.00 | 2-13 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.35 | 22-26 |
| 026 Reforma - Versalles | 9 / 14 | 0.00 | 0.34 | 7-14 |
| 115 Roma-Dinamarca | 3 / 25 | 0.18 | 0.00 | 1-10 |
| 256 Gómez Farías-Sadi Carnot | 14 / 18 | 0.00 | 0.16 | 12-17 |
| 008 Reforma - General Prim | 8 / 16 | 0.01 | 0.12 | 5-15 |
| 020 Reforma- Río Támesis | 13 / 21 | 0.00 | 0.12 | 11-20 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/9) a 041 (1/25)
2. Llevar **8 bicis** de 116 (17/19) a 115 (3/25)
3. Llevar **6 bicis** de 113 (15/15) a 010 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1846 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
