# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 19:36 (hora de Ciudad de México).

## Último pronóstico: 22/12 19:36 a 20:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 0.99 | 5-8 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.99 | 24-33 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.97 | 23-31 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.97 | 0.01 | 0-6 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.95 | 26-35 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.88 | 11-15 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.85 | 16-20 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.61 | 20-27 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.51 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (33/33) a 118 (0/16)
2. Llevar **6 bicis** de 048 (8/8) a 085 (0/12)
3. Llevar **11 bicis** de 260 (18/20) a 114 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2553 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.108 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
