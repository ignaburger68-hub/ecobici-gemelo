# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 09:09 (hora de Ciudad de México).

## Último pronóstico: 12/12 09:09 a 10:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.95 | 8-16 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.89 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 3 / 23 | 0.77 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.47 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 4 / 30 | 0.46 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 24 / 27 | 0.00 | 0.45 | 17-26 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.35 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 4 / 10 | 0.29 | 0.04 | 0-7 |
| 260 Av. Juárez-Balderas | 4 / 19 | 0.29 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.28 | 7-14 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 010 (24/27) a 041 (1/30)
2. Llevar **9 bicis** de 008 (17/17) a 020 (3/23)
3. Llevar **8 bicis** de 118 (15/19) a 450 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1798 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
