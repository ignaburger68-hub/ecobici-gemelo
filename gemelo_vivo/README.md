# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 21:07 (hora de Ciudad de México).

## Último pronóstico: 12/12 21:07 a 22:07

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
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.65 | 17-20 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.63 | 12-15 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.49 | 0.00 | 1-10 |
| 086 Sullivan-Insurgentes | 11 / 14 | 0.00 | 0.45 | 9-14 |
| 115 Roma-Dinamarca | 2 / 25 | 0.42 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 14 | 0.22 | 0.01 | 1-8 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.15 | 0.00 | 1-6 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 26 | 0.00 | 0.12 | 21-25 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.08 | 18-22 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (9/9) a 041 (2/28)
2. Llevar **11 bicis** de 116 (18/20) a 115 (2/25)
3. Llevar **4 bicis** de 086 (11/14) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1848 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
