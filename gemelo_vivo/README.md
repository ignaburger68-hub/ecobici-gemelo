# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 20:27 (hora de Ciudad de México).

## Último pronóstico: 30/11 20:27 a 21:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 22 | 0.96 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.89 | 23-33 |
| 117 Londres-Nápoles | 1 / 29 | 0.87 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 55 / 56 | 0.00 | 0.84 | 51-56 |
| 119 Turín-Abraham González | 1 / 25 | 0.78 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.74 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 048 (10/10) a 115 (0/22)
2. Llevar **16 bicis** de 450 (30/30) a 117 (1/29)
3. Llevar **11 bicis** de 555 (33/34) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

998 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.036 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
