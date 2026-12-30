# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 16:22 (hora de Ciudad de México).

## Último pronóstico: 30/12 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 19-23 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 13 | 0.90 | 0.01 | 0-8 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.81 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.59 | 14-20 |
| 555 Ribera de San Cosme - Insurg | 28 / 31 | 0.00 | 0.42 | 21-31 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.40 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 11 | 0.02 | 0.38 | 4-11 |
| 010 Reforma - Ramírez | 3 / 26 | 0.34 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 10 / 14 | 0.00 | 0.33 | 8-14 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (23/23) a 115 (0/23)
2. Llevar **10 bicis** de 260 (16/20) a 270 (1/32)
3. Llevar **11 bicis** de 555 (28/31) a 010 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3109 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
