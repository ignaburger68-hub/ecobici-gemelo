# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 18:01 (hora de Ciudad de México).

## Último pronóstico: 30/12 18:01 a 19:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.99 | 29-35 |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 0.98 | 25-31 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.80 | 22-26 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.78 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.63 | 10-16 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.60 | 0.00 | 3-15 |
| 008 Reforma - General Prim | 2 / 16 | 0.58 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 12 / 20 | 0.00 | 0.53 | 14-20 |
| 115 Roma-Dinamarca | 3 / 23 | 0.43 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (29/31) a 026 (0/13)
2. Llevar **13 bicis** de 031 (35/35) a 112 (1/22)
3. Llevar **9 bicis** de 259 (24/26) a 041 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3116 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
