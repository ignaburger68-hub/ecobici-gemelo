# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 23:09 (hora de Ciudad de México).

## Último pronóstico: 16/12 22:55 a 23:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.98 | 10-14 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 32 / 33 | 0.00 | 0.82 | 31-33 |
| 117 Londres-Nápoles | 1 / 28 | 0.75 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (28/28) a 115 (0/22)
2. Llevar **12 bicis** de 270 (30/30) a 118 (0/17)
3. Llevar **9 bicis** de 260 (21/21) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2140 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
