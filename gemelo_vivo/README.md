# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 18:47 (hora de Ciudad de México).

## Último pronóstico: 01/12 18:47 a 19:47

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
| 117 Londres-Nápoles | 0 / 26 | 1.00 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 13 | 1.00 | 0.01 | 0-7 |
| 048 Independencia - Azueta | 8 / 8 | 0.06 | 1.00 | 2-8 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 1.00 | 12-16 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.99 | 24-30 |
| 031 Hamburgo - Insurgentes | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 27 | 0.99 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 0 / 14 | 0.99 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (27/30) a 031 (0/26)
2. Llevar **20 bicis** de 029 (29/30) a 117 (0/26)
3. Llevar **14 bicis** de 260 (16/16) a 115 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1062 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.239 | 0.059 |
| Persistencia 0/1 | 0.239 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
