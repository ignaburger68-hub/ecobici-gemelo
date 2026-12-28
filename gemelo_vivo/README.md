# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 20:33 (hora de Ciudad de México).

## Último pronóstico: 27/12 20:32 a 21:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.7 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.97 | 24-29 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 28-33 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.82 | 16-20 |
| 008 Reforma - General Prim | 1 / 16 | 0.73 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 24 | 0.71 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 15 / 21 | 0.00 | 0.18 | 10-20 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.17 | 0.00 | 1-5 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.16 | 8-14 |
| 031 Hamburgo - Insurgentes | 4 / 32 | 0.16 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 115 (1/24)
2. Llevar **7 bicis** de 270 (29/29) a 008 (1/16)
3. Llevar **11 bicis** de 260 (19/20) a 031 (4/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2912 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
