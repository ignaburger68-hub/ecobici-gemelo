# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 14:26 (hora de Ciudad de México).

## Último pronóstico: 13/12 14:26 a 15:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 003 Reforma - Insurgentes | 0 / 26 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.98 | 17-25 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.91 | 24-31 |
| 048 Independencia - Azueta | 7 / 8 | 0.06 | 0.88 | 2-8 |
| 010 Reforma - Ramírez | 23 / 25 | 0.00 | 0.73 | 18-25 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.65 | 12-19 |
| 555 Ribera de San Cosme - Insurg | 25 / 30 | 0.00 | 0.44 | 20-30 |
| 112 Av. Morelos-Abraham González | 15 / 21 | 0.00 | 0.42 | 14-21 |
| 026 Reforma - Versalles | 9 / 12 | 0.00 | 0.42 | 6-12 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (28/28) a 003 (0/26)
2. Llevar **16 bicis** de 270 (30/31) a 031 (4/35)
3. Llevar **14 bicis** de 041 (25/25) a 255 (4/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1891 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
