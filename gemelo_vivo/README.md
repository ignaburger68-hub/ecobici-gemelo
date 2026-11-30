# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 12:51 (hora de Ciudad de México).

## Último pronóstico: 30/11 12:50 a 13:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 35 | 0.95 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 16 | 0.95 | 0.00 | 1-8 |
| 029 Reforma - Bucareli | 1 / 31 | 0.90 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.90 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 1 / 26 | 0.81 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.79 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 26 | 0.78 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.77 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (20/23) a 270 (0/31)
2. Llevar **9 bicis** de 113 (14/15) a 555 (2/35)
3. Llevar **20 bicis** de 107-108 (53/57) a 041 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

966 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
