# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 21:59 (hora de Ciudad de México).

## Último pronóstico: 04/12 21:59 a 22:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.94 | 28-30 |
| 117 Londres-Nápoles | 3 / 28 | 0.81 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.73 | 6-10 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.62 | 13-20 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.61 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 1 / 16 | 0.58 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.56 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 27 | 0.55 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.55 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (29/30) a 010 (0/26)
2. Llevar **10 bicis** de 260 (17/20) a 117 (3/28)
3. Llevar **9 bicis** de 112 (18/20) a 115 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1289 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.220 | 0.079 |
| Persistencia 0/1 | 0.220 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
