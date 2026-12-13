# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 15:24 (hora de Ciudad de México).

## Último pronóstico: 13/12 15:23 a 16:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 0.99 | 4-8 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 112 Av. Morelos-Abraham González | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.96 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.94 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 26 / 27 | 0.00 | 0.91 | 23-27 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.87 | 22-25 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.83 | 27-31 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.83 | 24-30 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (18/18) a 012 (0/13)
2. Llevar **8 bicis** de 270 (28/31) a 085 (0/14)
3. Llevar **14 bicis** de 555 (28/30) a 003 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1895 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
