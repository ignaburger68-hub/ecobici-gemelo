# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 11:20 (hora de Ciudad de México).

## Último pronóstico: 13/12 11:20 a 12:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.91 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.90 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 25 | 0.78 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 8 | 0.78 | 0.05 | 0-5 |
| 029 Reforma - Bucareli | 2 / 27 | 0.77 | 0.00 | 0-10 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.65 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (29/32) a 041 (2/26)
2. Llevar **18 bicis** de 107-108 (40/54) a 010 (0/25)
3. Llevar **10 bicis** de 114 (20/23) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1878 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
