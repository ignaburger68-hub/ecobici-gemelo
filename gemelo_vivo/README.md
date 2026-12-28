# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 13:38 (hora de Ciudad de México).

## Último pronóstico: 28/12 13:38 a 14:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 1 / 16 | 0.85 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.85 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.83 | 16-21 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.78 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.73 | 22-28 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.70 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.68 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.64 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 10 / 13 | 0.00 | 0.62 | 7-13 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.53 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (20/21) a 041 (1/25)
2. Llevar **9 bicis** de 098 (27/28) a 008 (1/16)
3. Llevar **6 bicis** de 113 (10/13) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2955 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
