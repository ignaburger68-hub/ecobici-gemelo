# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 18:30 (hora de Ciudad de México).

## Último pronóstico: 24/12 18:29 a 19:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 2 / 22 | 0.71 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.59 | 9-15 |
| 116 Londres-Roma | 3 / 23 | 0.54 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 28 | 0.47 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.29 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.27 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 13 / 20 | 0.00 | 0.26 | 12-20 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.25 | 8-14 |
| 026 Reforma - Versalles | 4 / 14 | 0.23 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 7 / 14 | 0.19 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (13/15) a 020 (2/22)
2. Llevar **7 bicis** de 260 (13/20) a 116 (3/23)
3. Llevar **12 bicis** de 555 (21/34) a 098 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2691 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.176 | 0.095 |
| Persistencia 0/1 | 0.176 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
