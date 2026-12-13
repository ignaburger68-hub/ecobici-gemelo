# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 15:52 (hora de Ciudad de México).

## Último pronóstico: 13/12 15:52 a 16:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.97 | 19-25 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.83 | 18-22 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.83 | 22-25 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.82 | 27-31 |
| 048 Independencia - Azueta | 6 / 8 | 0.06 | 0.64 | 2-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (30/30) a 085 (0/14)
2. Llevar **16 bicis** de 029 (28/28) a 255 (5/32)
3. Llevar **13 bicis** de 260 (18/18) a 107-108 (25/55)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1897 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
