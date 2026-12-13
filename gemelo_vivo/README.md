# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 06:06 (hora de Ciudad de México).

## Último pronóstico: 13/12 06:06 a 07:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.94 | 31-32 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.49 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 17 / 18 | 0.00 | 0.48 | 14-18 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.28 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.26 | 0.00 | 1-7 |
| 555 Ribera de San Cosme - Insurg | 27 / 33 | 0.00 | 0.22 | 25-33 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.22 | 12-15 |
| 086 Sullivan-Insurgentes | 7 / 15 | 0.19 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (31/32) a 041 (1/28)
2. Llevar **5 bicis** de 116 (21/21) a 086 (7/15)
3. Llevar **6 bicis** de 260 (19/19) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1859 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
