# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 14:48 (hora de Ciudad de México).

## Último pronóstico: 29/11 14:47 a 15:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 6-11 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.97 | 0.01 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.96 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 24 / 25 | 0.00 | 0.93 | 21-25 |
| 260 Av. Juárez-Balderas | 15 / 16 | 0.00 | 0.89 | 11-16 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.76 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.74 | 25-31 |
| 008 Reforma - General Prim | 1 / 17 | 0.68 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.60 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (24/25) a 255 (0/33)
2. Llevar **12 bicis** de 029 (33/33) a 020 (1/22)
3. Llevar **6 bicis** de 260 (15/16) a 012 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

903 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
