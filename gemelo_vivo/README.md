# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 19:08 (hora de Ciudad de México).

## Último pronóstico: 22/12 19:07 a 20:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 31-32 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 15-20 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.98 | 28-33 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.97 | 25-28 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.96 | 6-9 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.90 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 26 / 30 | 0.00 | 0.72 | 23-30 |
| 118 Liverpool-Dinamarca | 3 / 17 | 0.69 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.01 | 0.59 | 6-15 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (32/33) a 012 (1/14)
2. Llevar **13 bicis** de 029 (32/32) a 118 (3/17)
3. Llevar **9 bicis** de 270 (27/28) a 085 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2551 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
