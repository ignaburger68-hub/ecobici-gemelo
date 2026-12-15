# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 09:06 (hora de Ciudad de México).

## Último pronóstico: 15/12 09:06 a 10:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 1.00 | 13-17 |
| 115 Roma-Dinamarca | 26 / 26 | 0.00 | 1.00 | 22-26 |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 1.00 | 0.00 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.97 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.97 | 12-15 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.95 | 15-18 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.94 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.94 | 10-15 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.91 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (19/30) a 555 (0/33)
2. Llevar **11 bicis** de 113 (13/15) a 086 (1/15)
3. Llevar **18 bicis** de 115 (26/26) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2010 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
