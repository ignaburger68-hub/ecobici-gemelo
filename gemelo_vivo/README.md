# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 10:51 (hora de Ciudad de México).

## Último pronóstico: 12/12 10:50 a 11:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.87 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 2 / 37 | 0.80 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 8 | 0.76 | 0.01 | 0-4 |
| 029 Reforma - Bucareli | 3 / 32 | 0.72 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.72 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.65 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.45 | 8-14 |
| 010 Reforma - Ramírez | 25 / 27 | 0.00 | 0.37 | 14-26 |
| 026 Reforma - Versalles | 12 / 14 | 0.04 | 0.34 | 3-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 010 (25/27) a 041 (5/30)
2. Llevar **7 bicis** de 113 (14/15) a 086 (0/16)
3. Llevar **11 bicis** de 119 (23/27) a 260 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1805 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
