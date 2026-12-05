# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 18:25 (hora de Ciudad de México).

## Último pronóstico: 04/12 18:25 a 19:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 1.00 | 18-20 |
| 107-108 Tolsa-Balderas | 20 / 21 | 0.00 | 0.99 | 17-21 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.95 | 6-9 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.94 | 30-33 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.94 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 16 / 29 | 0.00 | 0.86 | 26-29 |
| 115 Roma-Dinamarca | 2 / 25 | 0.84 | 0.00 | 0-6 |
| 116 Londres-Roma | 14 / 16 | 0.01 | 0.78 | 8-16 |
| 010 Reforma - Ramírez | 2 / 24 | 0.75 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 5 / 14 | 0.64 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (17/20) a 115 (2/25)
2. Llevar **16 bicis** de 029 (29/33) a 010 (2/24)
3. Llevar **9 bicis** de 107-108 (20/21) a 012 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1274 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
