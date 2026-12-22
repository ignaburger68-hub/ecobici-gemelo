# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 17:42 (hora de Ciudad de México).

## Último pronóstico: 22/12 17:42 a 18:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 1.00 | 6-9 |
| 555 Ribera de San Cosme - Insurg | 29 / 34 | 0.00 | 0.98 | 33-34 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.97 | 24-34 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.91 | 11-16 |
| 029 Reforma - Bucareli | 28 / 32 | 0.00 | 0.74 | 26-32 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.01 | 0.70 | 6-14 |
| 119 Turín-Abraham González | 21 / 24 | 0.00 | 0.63 | 15-24 |
| 270 De la República-Ponciano Arr | 16 / 29 | 0.00 | 0.59 | 22-29 |
| 115 Roma-Dinamarca | 3 / 20 | 0.53 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/34) a 255 (2/33)
2. Llevar **16 bicis** de 260 (17/17) a 041 (3/32)
3. Llevar **10 bicis** de 086 (14/16) a 115 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2545 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
