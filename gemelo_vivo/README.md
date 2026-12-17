# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 06:02 (hora de Ciudad de México).

## Último pronóstico: 17/12 06:02 a 07:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.97 | 0.00 | 1-7 |
| 026 Reforma - Versalles | 0 / 15 | 0.95 | 0.00 | 1-8 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.57 | 25-28 |
| 256 Gómez Farías-Sadi Carnot | 19 / 21 | 0.00 | 0.54 | 16-21 |
| 010 Reforma - Ramírez | 13 / 23 | 0.00 | 0.46 | 16-23 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.45 | 26-29 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (30/30) a 008 (0/16)
2. Llevar **8 bicis** de 010 (13/23) a 118 (0/17)
3. Llevar **10 bicis** de 260 (21/21) a 114 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2143 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
