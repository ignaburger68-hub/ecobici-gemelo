# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 09:10 (hora de Ciudad de México).

## Último pronóstico: 18/12 09:10 a 10:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.97 | 19-22 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.85 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.69 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.68 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 3 / 11 | 0.56 | 0.04 | 0-8 |
| 026 Reforma - Versalles | 3 / 14 | 0.36 | 0.01 | 1-8 |
| 008 Reforma - General Prim | 11 / 17 | 0.00 | 0.31 | 10-17 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (20/22) a 086 (0/16)
2. Llevar **12 bicis** de 113 (15/15) a 256 (0/23)
3. Llevar **7 bicis** de 008 (11/17) a 020 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2225 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
