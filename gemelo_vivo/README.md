# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 19:22 (hora de Ciudad de México).

## Último pronóstico: 16/12 19:22 a 20:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 1.00 | 30-33 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 450 Ramos Arizpe- Av México Teno | 26 / 27 | 0.00 | 0.99 | 24-27 |
| 115 Roma-Dinamarca | 0 / 22 | 0.96 | 0.00 | 1-10 |
| 041 Reforma - Av. de la Repúblic | 24 / 29 | 0.00 | 0.91 | 27-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.91 | 23-26 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.90 | 12-16 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (34/34) a 115 (0/22)
2. Llevar **15 bicis** de 029 (32/33) a 114 (1/18)
3. Llevar **15 bicis** de 260 (21/21) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2124 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
