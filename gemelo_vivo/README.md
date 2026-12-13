# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 06:20 (hora de Ciudad de México).

## Último pronóstico: 13/12 06:20 a 07:20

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
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.97 | 14-19 |
| 270 De la República-Ponciano Arr | 30 / 32 | 0.00 | 0.76 | 29-32 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.66 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 6 / 14 | 0.41 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.38 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.28 | 12-15 |
| 555 Ribera de San Cosme - Insurg | 29 / 33 | 0.00 | 0.28 | 25-32 |
| 256 Gómez Farías-Sadi Carnot | 16 / 18 | 0.00 | 0.16 | 12-17 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 270 (30/32) a 112 (0/23)
2. Llevar **6 bicis** de 555 (29/33) a 086 (6/14)
3. Llevar **7 bicis** de 260 (19/19) a 041 (1/28)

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
