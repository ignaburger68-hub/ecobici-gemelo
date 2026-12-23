# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 17:31 (hora de Ciudad de México).

## Último pronóstico: 23/12 17:31 a 18:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 1.00 | 31-32 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.88 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.87 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 25 / 31 | 0.00 | 0.84 | 28-31 |
| 116 Londres-Roma | 1 / 23 | 0.78 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 30 / 32 | 0.00 | 0.74 | 21-32 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.71 | 12-21 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.68 | 26-33 |
| 086 Sullivan-Insurgentes | 12 / 17 | 0.00 | 0.66 | 10-17 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/32) a 255 (2/35)
2. Llevar **17 bicis** de 260 (19/19) a 116 (1/23)
3. Llevar **11 bicis** de 450 (25/31) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2616 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
