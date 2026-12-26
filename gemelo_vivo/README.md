# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 12:51 (hora de Ciudad de México).

## Último pronóstico: 26/12 12:51 a 13:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 1 / 24 | 0.74 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.61 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.42 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.36 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.22 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.14 | 6-12 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.08 | 0.00 | 2-10 |
| 026 Reforma - Versalles | 6 / 14 | 0.08 | 0.00 | 2-9 |
| 048 Independencia - Azueta | 5 / 11 | 0.06 | 0.03 | 2-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (25/32) a 041 (0/31)
2. Llevar **5 bicis** de 012 (10/13) a 115 (1/24)
3. Llevar **5 bicis** de 116 (16/23) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2809 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
