# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 15:38 (hora de Ciudad de México).

## Último pronóstico: 13/12 15:38 a 16:38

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
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 24 | 0.00 | 0.99 | 22-24 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.95 | 27-31 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.92 | 25-28 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.91 | 25-30 |
| 041 Reforma - Av. de la Repúblic | 24 / 25 | 0.00 | 0.86 | 19-25 |
| 048 Independencia - Azueta | 7 / 8 | 0.02 | 0.85 | 4-8 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.83 | 17-22 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (30/31) a 003 (1/26)
2. Llevar **8 bicis** de 260 (18/18) a 085 (0/14)
3. Llevar **16 bicis** de 555 (29/30) a 255 (6/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1896 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
