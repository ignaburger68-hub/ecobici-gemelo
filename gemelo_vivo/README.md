# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 09:52 (hora de Ciudad de México).

## Último pronóstico: 12/12 09:52 a 10:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 8 | 0.96 | 0.05 | 0-6 |
| 010 Reforma - Ramírez | 25 / 27 | 0.00 | 0.81 | 22-27 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.72 | 21-27 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.69 | 10-14 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.54 | 0.00 | 1-11 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.52 | 11-16 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.41 | 0.00 | 2-16 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.40 | 13-18 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.38 | 0.01 | 1-10 |
| 026 Reforma - Versalles | 9 / 14 | 0.01 | 0.32 | 6-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 010 (25/27) a 020 (2/23)
2. Llevar **7 bicis** de 119 (26/27) a 041 (3/30)
3. Llevar **3 bicis** de 113 (13/14) a 048 (0/8)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1801 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
