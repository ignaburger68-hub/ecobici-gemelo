# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 19:41 (hora de Ciudad de México).

## Último pronóstico: 24/12 19:41 a 20:41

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
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.83 | 12-15 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.79 | 18-21 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.64 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 1 / 28 | 0.47 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.39 | 11-15 |
| 026 Reforma - Versalles | 3 / 14 | 0.22 | 0.00 | 0-5 |
| 116 Londres-Roma | 3 / 23 | 0.22 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.19 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 4 / 26 | 0.09 | 0.00 | 1-7 |
| 555 Ribera de San Cosme - Insurg | 27 / 34 | 0.00 | 0.09 | 22-31 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (14/15) a 020 (1/22)
2. Llevar **11 bicis** de 260 (20/21) a 098 (1/28)
3. Llevar **8 bicis** de 012 (13/15) a 116 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2696 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
