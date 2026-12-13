# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 19:55 (hora de Ciudad de México).

## Último pronóstico: 12/12 19:55 a 20:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 0.60 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.52 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.49 | 0.00 | 1-14 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.47 | 20-23 |
| 026 Reforma - Versalles | 9 / 14 | 0.00 | 0.38 | 7-14 |
| 116 Londres-Roma | 16 / 20 | 0.00 | 0.29 | 14-20 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.24 | 0.01 | 1-8 |
| 115 Roma-Dinamarca | 4 / 25 | 0.13 | 0.00 | 2-12 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.09 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (15/15) a 041 (2/27)
2. Llevar **5 bicis** de 026 (9/14) a 256 (1/18)
3. Llevar **3 bicis** de 048 (7/9) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1843 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
