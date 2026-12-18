# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 07:59 (hora de Ciudad de México).

## Último pronóstico: 18/12 07:59 a 08:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.02 | 0.86 | 9-25 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.81 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 6 / 12 | 0.63 | 0.01 | 0-5 |
| 085 Rosas Moreno - Sullivan | 8 / 15 | 0.56 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 8 / 14 | 0.00 | 0.53 | 8-14 |
| 041 Reforma - Av. de la Repúblic | 8 / 31 | 0.53 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 10 / 19 | 0.52 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (18/26) a 086 (0/16)
2. Llevar **12 bicis** de 270 (31/31) a 020 (0/20)
3. Llevar **7 bicis** de 113 (8/14) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2220 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
