# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 06:16 (hora de Ciudad de México).

## Último pronóstico: 28/12 06:16 a 07:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**5.8 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 23 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.71 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.50 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 21 / 23 | 0.00 | 0.47 | 20-23 |
| 026 Reforma - Versalles | 10 / 13 | 0.00 | 0.46 | 10-13 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.21 | 5-10 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.20 | 14-20 |
| 041 Reforma - Av. de la Repúblic | 3 / 20 | 0.17 | 0.00 | 1-7 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.00 | 0.16 | 8-13 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (10/13) a 116 (0/23)
2. Llevar **7 bicis** de 112 (21/23) a 008 (0/16)
3. Llevar **7 bicis** de 260 (19/21) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2926 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
