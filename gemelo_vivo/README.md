# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 18:18 (hora de Ciudad de México).

## Último pronóstico: 11/12 18:18 a 19:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.99 | 19-21 |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 0.99 | 6-8 |
| 112 Av. Morelos-Abraham González | 23 / 23 | 0.00 | 0.98 | 19-23 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.02 | 0.96 | 6-12 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.96 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 26 | 0.94 | 0.00 | 1-11 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.89 | 30-33 |
| 119 Turín-Abraham González | 21 / 22 | 0.00 | 0.89 | 15-22 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 26 | 0.00 | 0.86 | 24-26 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.85 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (20/21) a 020 (1/22)
2. Llevar **12 bicis** de 029 (28/33) a 118 (2/19)
3. Llevar **6 bicis** de 048 (8/8) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1776 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.203 | 0.096 |
| Persistencia | 0.201 | 0.087 |
| Persistencia 0/1 | 0.201 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
