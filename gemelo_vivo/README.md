# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 14:58 (hora de Ciudad de México).

## Último pronóstico: 11/12 14:58 a 15:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 1 / 22 | 0.78 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 10 / 13 | 0.00 | 0.75 | 6-13 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.73 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 14 | 0.03 | 0.49 | 4-13 |
| 085 Rosas Moreno - Sullivan | 4 / 15 | 0.46 | 0.00 | 0-7 |
| 116 Londres-Roma | 15 / 21 | 0.00 | 0.39 | 12-21 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.01 | 0.38 | 9-20 |
| 270 De la República-Ponciano Arr | 7 / 31 | 0.36 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 5 / 9 | 0.26 | 0.29 | 2-9 |
| 119 Turín-Abraham González | 7 / 24 | 0.26 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (10/13) a 012 (2/14)
2. Llevar **9 bicis** de 116 (15/21) a 020 (1/22)
3. Llevar **7 bicis** de 260 (17/21) a 270 (7/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1762 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
