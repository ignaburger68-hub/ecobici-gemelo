# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 14:12 (hora de Ciudad de México).

## Último pronóstico: 13/12 14:12 a 15:12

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
| 048 Independencia - Azueta | 8 / 8 | 0.07 | 0.99 | 2-8 |
| 010 Reforma - Ramírez | 24 / 25 | 0.00 | 0.90 | 19-25 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.88 | 14-19 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.76 | 23-30 |
| 003 Reforma - Insurgentes | 2 / 26 | 0.62 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 21 / 25 | 0.00 | 0.61 | 16-25 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.59 | 0.12 | 1-12 |
| 020 Reforma- Río Támesis | 12 / 16 | 0.00 | 0.46 | 8-16 |
| 026 Reforma - Versalles | 8 / 12 | 0.01 | 0.31 | 5-12 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (28/28) a 003 (2/26)
2. Llevar **13 bicis** de 010 (24/25) a 031 (4/35)
3. Llevar **11 bicis** de 260 (18/19) a 255 (3/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1890 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
