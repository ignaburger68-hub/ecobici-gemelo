# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 14:31 (hora de Ciudad de México).

## Último pronóstico: 26/12 14:31 a 15:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 24 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.72 | 5-11 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.72 | 10-15 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.52 | 0.01 | 0-8 |
| 026 Reforma - Versalles | 2 / 12 | 0.41 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.41 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 31 / 35 | 0.00 | 0.34 | 25-35 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.29 | 13-21 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 012 (14/15) a 041 (0/31)
2. Llevar **5 bicis** de 048 (10/11) a 115 (0/24)
3. Llevar **9 bicis** de 555 (31/35) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2816 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
