# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 16:37 (hora de Ciudad de México).

## Último pronóstico: 20/12 16:37 a 17:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 27-33 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.98 | 21-29 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.81 | 11-17 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.77 | 4-9 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.77 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.66 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.65 | 13-17 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.62 | 25-31 |
| 031 Hamburgo - Insurgentes | 31 / 35 | 0.00 | 0.57 | 27-35 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.47 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (29/29) a 255 (1/33)
2. Llevar **7 bicis** de 029 (33/33) a 012 (1/12)
3. Llevar **9 bicis** de 260 (16/17) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2399 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
