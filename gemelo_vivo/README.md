# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 19:52 (hora de Ciudad de México).

## Último pronóstico: 07/12 19:52 a 20:52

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
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.94 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.93 | 26-32 |
| 114 Lucerna-Abraham González | 2 / 20 | 0.88 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.77 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.71 | 4-9 |
| 117 Londres-Nápoles | 2 / 29 | 0.68 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 2 / 13 | 0.62 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 11 | 0.62 | 0.01 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 25 | 0.00 | 0.52 | 20-25 |
| 029 Reforma - Bucareli | 28 / 29 | 0.00 | 0.51 | 18-28 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (31/32) a 114 (2/20)
2. Llevar **11 bicis** de 260 (18/19) a 020 (2/18)
3. Llevar **14 bicis** de 259 (22/25) a 117 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1496 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
