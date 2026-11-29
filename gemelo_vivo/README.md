# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 12:11 (hora de Ciudad de México).

## Último pronóstico: 29/11 12:11 a 13:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.89 | 7-11 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.85 | 23-31 |
| 008 Reforma - General Prim | 1 / 17 | 0.83 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.80 | 10-17 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.72 | 0.01 | 0-7 |
| 010 Reforma - Ramírez | 3 / 26 | 0.72 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.72 | 22-27 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (30/31) a 010 (3/26)
2. Llevar **8 bicis** de 260 (15/17) a 085 (0/13)
3. Llevar **6 bicis** de 048 (10/11) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

892 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
