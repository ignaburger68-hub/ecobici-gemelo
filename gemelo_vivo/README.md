# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 20:24 (hora de Ciudad de México).

## Último pronóstico: 24/12 20:24 a 21:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 116 Londres-Roma | 1 / 23 | 0.72 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.65 | 12-15 |
| 010 Reforma - Ramírez | 3 / 26 | 0.28 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.18 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.13 | 0.00 | 1-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 28 | 0.08 | 0.00 | 1-5 |
| 026 Reforma - Versalles | 4 / 14 | 0.04 | 0.00 | 2-6 |
| 048 Independencia - Azueta | 3 / 10 | 0.04 | 0.01 | 2-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (21/21) a 116 (1/23)
2. Llevar **9 bicis** de 086 (15/15) a 010 (3/26)
3. Llevar **5 bicis** de 012 (14/15) a 085 (3/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2699 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.176 | 0.094 |
| Persistencia 0/1 | 0.176 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
