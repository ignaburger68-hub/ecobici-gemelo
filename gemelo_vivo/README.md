# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 13:58 (hora de Ciudad de México).

## Último pronóstico: 13/12 13:58 a 14:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.98 | 18-25 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.97 | 0.06 | 1-10 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.79 | 13-19 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.78 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.76 | 0.01 | 0-7 |
| 020 Reforma- Río Támesis | 14 / 16 | 0.00 | 0.70 | 9-16 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.69 | 24-31 |
| 010 Reforma - Ramírez | 23 / 26 | 0.00 | 0.62 | 18-26 |
| 048 Independencia - Azueta | 5 / 8 | 0.12 | 0.62 | 2-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 041 (25/25) a 003 (1/26)
2. Llevar **7 bicis** de 029 (28/28) a 086 (0/13)
3. Llevar **14 bicis** de 270 (27/31) a 031 (5/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1889 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
