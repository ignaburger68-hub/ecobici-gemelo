# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 16:44 (hora de Ciudad de México).

## Último pronóstico: 06/12 16:44 a 17:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.93 | 26-32 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.68 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.58 | 5-11 |
| 008 Reforma - General Prim | 1 / 17 | 0.54 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.51 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.36 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 29 | 0.35 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (31/32) a 256 (0/18)
2. Llevar **11 bicis** de 260 (21/21) a 118 (0/18)
3. Llevar **4 bicis** de 048 (9/11) a 085 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1411 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
