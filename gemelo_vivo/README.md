# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 17:57 (hora de Ciudad de México).

## Último pronóstico: 08/12 17:57 a 18:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 19-20 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.12 | 0-9 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.95 | 0.00 | 1-10 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.92 | 28-33 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.86 | 11-19 |
| 086 Sullivan-Insurgentes | 12 / 13 | 0.09 | 0.83 | 2-13 |
| 113 General Prim-Versalles | 12 / 13 | 0.09 | 0.66 | 2-12 |
| 010 Reforma - Ramírez | 2 / 23 | 0.63 | 0.00 | 0-8 |
| 008 Reforma - General Prim | 13 / 14 | 0.04 | 0.58 | 4-13 |
| 118 Liverpool-Dinamarca | 3 / 16 | 0.57 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (20/20) a 259 (0/24)
2. Llevar **13 bicis** de 029 (31/33) a 010 (2/23)
3. Llevar **7 bicis** de 116 (18/19) a 118 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1560 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
