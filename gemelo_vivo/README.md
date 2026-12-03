# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 18:08 (hora de Ciudad de México).

## Último pronóstico: 02/12 18:08 a 19:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 20 | 1.00 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 24 / 25 | 0.00 | 0.99 | 22-25 |
| 260 Av. Juárez-Balderas | 12 / 14 | 0.00 | 0.99 | 13-14 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.95 | 26-28 |
| 008 Reforma - General Prim | 2 / 12 | 0.90 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 24 | 0.00 | 0.88 | 21-24 |
| 041 Reforma - Av. de la Repúblic | 24 / 27 | 0.00 | 0.72 | 21-27 |
| 026 Reforma - Versalles | 3 / 10 | 0.66 | 0.14 | 1-9 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.66 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (24/25) a 115 (0/20)
2. Llevar **11 bicis** de 260 (12/14) a 020 (0/15)
3. Llevar **14 bicis** de 450 (26/28) a 031 (9/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1130 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.238 | 0.084 |
| Persistencia | 0.240 | 0.062 |
| Persistencia 0/1 | 0.240 | 0.062 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
