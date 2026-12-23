# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 10:06 (hora de Ciudad de México).

## Último pronóstico: 23/12 10:06 a 11:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.88 | 12-15 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.84 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.75 | 6-11 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.69 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.66 | 15-19 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.65 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (30/30) a 041 (0/32)
2. Llevar **9 bicis** de 113 (14/15) a 086 (0/17)
3. Llevar **11 bicis** de 118 (17/19) a 260 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2585 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
