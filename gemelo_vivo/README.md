# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 13:01 (hora de Ciudad de México).

## Último pronóstico: 13/12 13:01 a 14:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 8 / 8 | 0.05 | 0.98 | 2-8 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.97 | 12-19 |
| 010 Reforma - Ramírez | 0 / 26 | 0.96 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.96 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.82 | 22-30 |
| 115 Roma-Dinamarca | 1 / 24 | 0.81 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (19/19) a 086 (0/14)
2. Llevar **13 bicis** de 555 (29/30) a 010 (0/26)
3. Llevar **5 bicis** de 048 (8/8) a 026 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1885 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
