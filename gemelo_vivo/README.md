# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 19:55 (hora de Ciudad de México).

## Último pronóstico: 24/12 19:55 a 20:55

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
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 19-21 |
| 098 Emilio Dondé-Av. Balderas | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.85 | 12-15 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.72 | 13-15 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.59 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 23 | 0.47 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 3 / 14 | 0.16 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 28 / 34 | 0.00 | 0.11 | 22-32 |
| 010 Reforma - Ramírez | 5 / 26 | 0.07 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.04 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 116 (2/23)
2. Llevar **10 bicis** de 086 (14/15) a 020 (1/22)
3. Llevar **7 bicis** de 012 (14/15) a 098 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2697 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
