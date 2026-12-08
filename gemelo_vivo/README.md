# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 19:09 (hora de Ciudad de México).

## Último pronóstico: 07/12 19:09 a 20:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.7 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.92 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 23 | 0.91 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 27 / 32 | 0.00 | 0.90 | 25-32 |
| 048 Independencia - Azueta | 8 / 9 | 0.11 | 0.86 | 1-8 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.85 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 5 / 28 | 0.72 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 14 / 18 | 0.00 | 0.60 | 12-18 |
| 020 Reforma- Río Támesis | 6 / 19 | 0.47 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.47 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.42 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (27/32) a 117 (5/28)
2. Llevar **9 bicis** de 260 (14/18) a 086 (1/15)
3. Llevar **11 bicis** de 029 (22/30) a 010 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1493 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
