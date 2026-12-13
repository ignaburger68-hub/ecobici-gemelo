# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 20:52 (hora de Ciudad de México).

## Último pronóstico: 12/12 20:52 a 21:52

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
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.64 | 23-26 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.62 | 0.00 | 1-12 |
| 116 Londres-Roma | 17 / 20 | 0.00 | 0.46 | 16-20 |
| 115 Roma-Dinamarca | 3 / 25 | 0.26 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 3 / 12 | 0.24 | 0.03 | 1-9 |
| 086 Sullivan-Insurgentes | 9 / 14 | 0.00 | 0.23 | 7-14 |
| 010 Reforma - Ramírez | 5 / 26 | 0.09 | 0.00 | 2-10 |
| 256 Gómez Farías-Sadi Carnot | 14 / 18 | 0.00 | 0.07 | 12-17 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/9) a 041 (1/27)
2. Llevar **7 bicis** de 113 (15/15) a 115 (3/25)
3. Llevar **9 bicis** de 116 (17/20) a 010 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1847 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
