# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 17:17 (hora de Ciudad de México).

## Último pronóstico: 23/12 17:17 a 18:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.99 | 18-20 |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.99 | 25-32 |
| 555 Ribera de San Cosme - Insurg | 25 / 32 | 0.00 | 0.99 | 30-32 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.92 | 16-22 |
| 117 Londres-Nápoles | 26 / 27 | 0.00 | 0.86 | 16-25 |
| 029 Reforma - Bucareli | 25 / 32 | 0.00 | 0.84 | 27-32 |
| 086 Sullivan-Insurgentes | 11 / 17 | 0.00 | 0.84 | 12-17 |
| 450 Ramos Arizpe- Av México Teno | 23 / 30 | 0.00 | 0.80 | 26-30 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.66 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.65 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (25/32) a 107-108 (15/54)
2. Llevar **17 bicis** de 260 (18/20) a 255 (7/35)
3. Llevar **13 bicis** de 031 (32/32) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2615 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
