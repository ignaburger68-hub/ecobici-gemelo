# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 16:22 (hora de Ciudad de México).

## Último pronóstico: 20/12 16:22 a 17:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 6-10 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.82 | 22-29 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.75 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.75 | 25-31 |
| 260 Av. Juárez-Balderas | 15 / 18 | 0.00 | 0.49 | 11-18 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.45 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.45 | 24-31 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 010 (0/25)
2. Llevar **14 bicis** de 270 (27/29) a 256 (0/22)
3. Llevar **5 bicis** de 048 (10/10) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2398 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
