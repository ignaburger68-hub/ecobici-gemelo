# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 21:15 (hora de Ciudad de México).

## Último pronóstico: 27/12 21:15 a 22:15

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 19 / 20 | 0.00 | 0.79 | 15-20 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.62 | 7-10 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.45 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.43 | 16-21 |
| 008 Reforma - General Prim | 2 / 16 | 0.41 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 24 | 0.37 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.08 | 8-14 |
| 010 Reforma - Ramírez | 4 / 24 | 0.08 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 029 (33/33) a 085 (0/11)
2. Llevar **8 bicis** de 041 (19/20) a 008 (2/16)
3. Llevar **5 bicis** de 048 (9/10) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2915 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
