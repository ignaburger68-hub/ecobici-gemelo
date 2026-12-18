# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 18:12 (hora de Ciudad de México).

## Último pronóstico: 17/12 18:11 a 19:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 15 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 27 / 32 | 0.00 | 0.99 | 30-32 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.98 | 15-18 |
| 048 Independencia - Azueta | 7 / 8 | 0.01 | 0.97 | 5-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.82 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.81 | 11-16 |
| 118 Liverpool-Dinamarca | 2 / 16 | 0.76 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 22 / 29 | 0.00 | 0.73 | 25-29 |
| 026 Reforma - Versalles | 2 / 15 | 0.72 | 0.00 | 1-8 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.62 | 15-22 |
| 012 Río Lerma - Villalongín | 10 / 11 | 0.07 | 0.61 | 3-11 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (27/32) a 255 (1/32)
2. Llevar **11 bicis** de 260 (17/18) a 118 (2/16)
3. Llevar **6 bicis** de 048 (7/8) a 026 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2191 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
