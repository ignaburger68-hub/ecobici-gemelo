# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 20:20 (hora de Ciudad de México).

## Último pronóstico: 07/12 20:20 a 21:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 18 | 0.97 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.90 | 25-32 |
| 117 Londres-Nápoles | 1 / 29 | 0.82 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 9 | 0.00 | 0.70 | 5-9 |
| 115 Roma-Dinamarca | 2 / 22 | 0.65 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.58 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 26 / 30 | 0.00 | 0.52 | 23-30 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.50 | 12-20 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.49 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 26 / 30 | 0.00 | 0.45 | 24-30 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (31/32) a 117 (1/29)
2. Llevar **10 bicis** de 029 (26/30) a 020 (0/18)
3. Llevar **9 bicis** de 260 (15/20) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1498 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.216 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
