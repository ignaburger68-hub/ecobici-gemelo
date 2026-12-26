# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 13:48 (hora de Ciudad de México).

## Último pronóstico: 26/12 13:48 a 14:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.83 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.48 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.48 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.44 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.37 | 7-13 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.28 | 7-13 |
| 450 Ramos Arizpe- Av México Teno | 4 / 30 | 0.24 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.23 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 4 / 33 | 0.20 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (11/13) a 115 (0/24)
2. Llevar **6 bicis** de 012 (11/13) a 118 (1/19)
3. Llevar **9 bicis** de 116 (18/23) a 041 (4/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2813 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
