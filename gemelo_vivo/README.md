# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 09:38 (hora de Ciudad de México).

## Último pronóstico: 12/12 09:38 a 10:38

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
| 010 Reforma - Ramírez | 26 / 27 | 0.00 | 0.90 | 22-27 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.70 | 12-17 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.65 | 22-28 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.64 | 10-15 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.62 | 0.00 | 1-11 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.60 | 15-19 |
| 048 Independencia - Azueta | 2 / 10 | 0.40 | 0.04 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.33 | 0.00 | 2-17 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.27 | 0.00 | 1-12 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.18 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 010 (26/27) a 020 (2/23)
2. Llevar **7 bicis** de 008 (16/17) a 041 (4/30)
3. Llevar **5 bicis** de 119 (27/28) a 260 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1800 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
