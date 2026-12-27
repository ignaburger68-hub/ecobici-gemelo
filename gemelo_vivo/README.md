# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 12:55 (hora de Ciudad de México).

## Último pronóstico: 27/12 12:55 a 13:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 26 | 0.90 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.85 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.80 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.79 | 12-21 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.73 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 2 / 34 | 0.66 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 2 / 24 | 0.64 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (20/21) a 086 (0/16)
2. Llevar **7 bicis** de 048 (11/11) a 010 (1/26)
3. Llevar **7 bicis** de 041 (17/25) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2880 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
