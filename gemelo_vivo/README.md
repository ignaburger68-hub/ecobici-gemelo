# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 20:21 (hora de Ciudad de México).

## Último pronóstico: 28/12 20:21 a 21:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.94 | 19-21 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.89 | 31-34 |
| 010 Reforma - Ramírez | 1 / 26 | 0.86 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 15 | 0.76 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 19 / 21 | 0.00 | 0.69 | 15-21 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.62 | 11-15 |
| 098 Emilio Dondé-Av. Balderas | 27 / 31 | 0.00 | 0.58 | 27-31 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.58 | 0.00 | 2-14 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.46 | 28-35 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (17/17) a 010 (1/26)
2. Llevar **15 bicis** de 260 (19/21) a 555 (3/35)
3. Llevar **10 bicis** de 029 (32/34) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2983 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
