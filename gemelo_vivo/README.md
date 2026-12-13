# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 10:09 (hora de Ciudad de México).

## Último pronóstico: 13/12 10:09 a 11:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 031 Hamburgo - Insurgentes | 0 / 35 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.93 | 11-20 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.91 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.81 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.78 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 25 | 0.71 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.69 | 20-25 |
| 029 Reforma - Bucareli | 4 / 27 | 0.56 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 259 (24/25) a 041 (3/27)
2. Llevar **9 bicis** de 116 (21/21) a 031 (0/35)
3. Llevar **8 bicis** de 113 (15/15) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1873 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
