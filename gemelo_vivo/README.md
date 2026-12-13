# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 13:44 (hora de Ciudad de México).

## Último pronóstico: 13/12 13:43 a 14:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.98 | 17-25 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.96 | 0.03 | 1-9 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.85 | 13-19 |
| 048 Independencia - Azueta | 7 / 8 | 0.09 | 0.83 | 2-8 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.81 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 27 / 30 | 0.00 | 0.61 | 20-30 |
| 010 Reforma - Ramírez | 23 / 26 | 0.00 | 0.56 | 17-26 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.41 | 0.02 | 1-8 |
| 008 Reforma - General Prim | 3 / 17 | 0.36 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 041 (25/25) a 003 (1/26)
2. Llevar **8 bicis** de 029 (28/28) a 086 (0/14)
3. Llevar **8 bicis** de 260 (18/19) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1888 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
