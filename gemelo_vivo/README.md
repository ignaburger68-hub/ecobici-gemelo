# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 11:10 (hora de Ciudad de México).

## Último pronóstico: 26/12 11:10 a 12:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.74 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.55 | 13-20 |
| 026 Reforma - Versalles | 2 / 14 | 0.52 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.12 | 9-14 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.11 | 7-12 |
| 003 Reforma - Insurgentes | 4 / 28 | 0.11 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.06 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (16/20) a 041 (1/31)
2. Llevar **6 bicis** de 085 (12/15) a 112 (0/23)
3. Llevar **4 bicis** de 012 (10/13) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2802 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
