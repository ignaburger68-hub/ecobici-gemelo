# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 21:27 (hora de Ciudad de México).

## Último pronóstico: 02/12 21:27 a 22:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 23-27 |
| 115 Roma-Dinamarca | 0 / 20 | 0.99 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 117 Londres-Nápoles | 0 / 26 | 0.99 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 26 / 26 | 0.00 | 0.98 | 19-26 |
| 116 Londres-Roma | 0 / 21 | 0.97 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.91 | 25-28 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.89 | 23-25 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.88 | 10-14 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (26/26) a 115 (0/20)
2. Llevar **17 bicis** de 098 (27/27) a 117 (0/26)
3. Llevar **13 bicis** de 450 (27/28) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1144 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.039 |
| Sin resincronizar | 0.236 | 0.086 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
