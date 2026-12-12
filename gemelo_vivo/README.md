# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 12:02 (hora de Ciudad de México).

## Último pronóstico: 12/12 12:01 a 13:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 9-14 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.79 | 12-17 |
| 010 Reforma - Ramírez | 26 / 27 | 0.00 | 0.72 | 20-27 |
| 048 Independencia - Azueta | 5 / 8 | 0.03 | 0.50 | 3-8 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.21 | 0.01 | 3-17 |
| 119 Turín-Abraham González | 21 / 26 | 0.00 | 0.19 | 19-26 |
| 450 Ramos Arizpe- Av México Teno | 3 / 30 | 0.13 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.12 | 0.01 | 1-9 |
| 260 Av. Juárez-Balderas | 11 / 21 | 0.00 | 0.10 | 9-19 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (14/14) a 041 (5/30)
2. Llevar **7 bicis** de 113 (15/15) a 450 (3/30)
3. Llevar **8 bicis** de 008 (16/17) a 031 (5/37)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1810 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
