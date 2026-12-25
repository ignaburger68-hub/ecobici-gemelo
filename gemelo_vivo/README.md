# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 18:44 (hora de Ciudad de México).

## Último pronóstico: 24/12 18:44 a 19:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 1 / 22 | 0.76 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 23 | 0.55 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.53 | 9-15 |
| 098 Emilio Dondé-Av. Balderas | 2 / 28 | 0.50 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.28 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.23 | 8-14 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.21 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 4 / 9 | 0.08 | 0.17 | 2-9 |
| 114 Lucerna-Abraham González | 6 / 23 | 0.17 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 6 / 14 | 0.15 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (13/15) a 020 (1/22)
2. Llevar **9 bicis** de 260 (14/21) a 116 (2/23)
3. Llevar **5 bicis** de 012 (13/15) a 098 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2692 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.176 | 0.094 |
| Persistencia 0/1 | 0.176 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
