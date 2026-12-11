# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 15:12 (hora de Ciudad de México).

## Último pronóstico: 11/12 15:12 a 16:12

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
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.73 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.67 | 25-30 |
| 048 Independencia - Azueta | 2 / 9 | 0.61 | 0.19 | 1-8 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.61 | 0.01 | 0-7 |
| 117 Londres-Nápoles | 27 / 31 | 0.00 | 0.54 | 23-31 |
| 113 General Prim-Versalles | 12 / 14 | 0.03 | 0.49 | 5-14 |
| 270 De la República-Ponciano Arr | 8 / 31 | 0.46 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.41 | 0.00 | 1-8 |
| 119 Turín-Abraham González | 7 / 21 | 0.39 | 0.00 | 0-9 |
| 086 Sullivan-Insurgentes | 6 / 12 | 0.14 | 0.38 | 1-11 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 098 (28/30) a 085 (2/15)
2. Llevar **14 bicis** de 117 (27/31) a 270 (8/31)
3. Llevar **5 bicis** de 260 (17/21) a 012 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1763 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
