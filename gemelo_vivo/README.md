# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 12:25 (hora de Ciudad de México).

## Último pronóstico: 29/11 12:25 a 13:25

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
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.82 | 24-32 |
| 026 Reforma - Versalles | 1 / 14 | 0.82 | 0.01 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.73 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.71 | 6-11 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.70 | 0.00 | 0-9 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.68 | 22-27 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (31/32) a 008 (0/17)
2. Llevar **8 bicis** de 260 (14/17) a 020 (2/22)
3. Llevar **7 bicis** de 119 (25/27) a 086 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

893 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
