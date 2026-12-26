# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 12:36 (hora de Ciudad de México).

## Último pronóstico: 26/12 12:36 a 13:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.60 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 24 | 0.53 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.36 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.21 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.21 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 3 / 11 | 0.20 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 5 / 14 | 0.17 | 0.00 | 1-8 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.15 | 0.00 | 1-9 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.14 | 6-12 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (27/32) a 041 (0/31)
2. Llevar **4 bicis** de 012 (10/13) a 115 (2/24)
3. Llevar **4 bicis** de 260 (14/21) a 112 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2808 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
