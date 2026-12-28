# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 20:47 (hora de Ciudad de México).

## Último pronóstico: 27/12 20:47 a 21:47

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 29-33 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.76 | 16-21 |
| 008 Reforma - General Prim | 1 / 16 | 0.75 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 24 | 0.74 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.65 | 6-10 |
| 041 Reforma - Av. de la Repúblic | 18 / 20 | 0.00 | 0.65 | 13-20 |
| 031 Hamburgo - Insurgentes | 2 / 32 | 0.53 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.29 | 10-15 |
| 270 De la República-Ponciano Arr | 26 / 29 | 0.00 | 0.26 | 23-29 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.07 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (33/33) a 008 (1/16)
2. Llevar **9 bicis** de 041 (18/20) a 115 (1/24)
3. Llevar **10 bicis** de 260 (20/21) a 031 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2913 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
