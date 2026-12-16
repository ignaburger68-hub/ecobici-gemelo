# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 22:40 (hora de Ciudad de México).

## Último pronóstico: 15/12 22:40 a 23:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 117 Londres-Nápoles | 0 / 30 | 1.00 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 33 / 33 | 0.00 | 0.99 | 31-33 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.00 | 0.97 | 8-13 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.97 | 25-30 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.96 | 6-11 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 450 (29/29) a 117 (0/30)
2. Llevar **10 bicis** de 263 (29/29) a 020 (1/15)
3. Llevar **12 bicis** de 555 (32/33) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2067 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
