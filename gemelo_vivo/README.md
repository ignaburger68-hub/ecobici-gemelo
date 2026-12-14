# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 08:44 (hora de Ciudad de México).

## Último pronóstico: 14/12 08:44 a 09:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 14-15 |
| 260 Av. Juárez-Balderas | 0 / 20 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 9 | 1.00 | 0.02 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.99 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.98 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.98 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.98 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 113 (15/15) a 259 (1/27)
2. Llevar **17 bicis** de 117 (29/30) a 270 (0/31)
3. Llevar **12 bicis** de 114 (13/23) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1938 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
