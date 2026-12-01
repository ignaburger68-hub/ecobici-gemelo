# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 20:13 (hora de Ciudad de México).

## Último pronóstico: 30/11 20:13 a 21:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 21 | 1.00 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 0 / 29 | 0.97 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.95 | 25-33 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.83 | 26-30 |
| 119 Turín-Abraham González | 1 / 25 | 0.80 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.80 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (34/34) a 114 (0/21)
2. Llevar **8 bicis** de 048 (10/10) a 117 (0/29)
3. Llevar **11 bicis** de 450 (29/30) a 115 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

997 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
