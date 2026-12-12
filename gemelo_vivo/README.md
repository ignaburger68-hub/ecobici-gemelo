# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 20:11 (hora de Ciudad de México).

## Último pronóstico: 11/12 20:11 a 21:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.92 | 27-29 |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.91 | 29-33 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.88 | 29-34 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.83 | 24-27 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.79 | 18-21 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.57 | 16-23 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.57 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 13 / 17 | 0.00 | 0.55 | 10-17 |
| 098 Emilio Dondé-Av. Balderas | 25 / 30 | 0.00 | 0.46 | 25-30 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 270 (32/33) a 118 (2/19)
2. Llevar **8 bicis** de 048 (10/10) a 020 (4/23)
3. Llevar **13 bicis** de 260 (18/21) a 003 (10/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1784 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
