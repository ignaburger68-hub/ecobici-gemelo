# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 20:34 (hora de Ciudad de México).

## Último pronóstico: 07/12 20:34 a 21:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 0.98 | 28-35 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.97 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.96 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.86 | 7-10 |
| 029 Reforma - Bucareli | 27 / 31 | 0.00 | 0.66 | 25-31 |
| 117 Londres-Nápoles | 2 / 30 | 0.63 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.59 | 25-30 |
| 003 Reforma - Insurgentes | 2 / 27 | 0.57 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.38 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 28 / 33 | 0.00 | 0.38 | 26-33 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (35/35) a 020 (0/17)
2. Llevar **14 bicis** de 029 (27/31) a 003 (2/27)
3. Llevar **6 bicis** de 048 (9/10) a 117 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1499 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
