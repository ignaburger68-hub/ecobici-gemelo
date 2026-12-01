# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 06:09 (hora de Ciudad de México).

## Último pronóstico: 01/12 06:09 a 07:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**5.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 1-7 |
| 107-108 Tolsa-Balderas | 57 / 57 | 0.00 | 0.98 | 45-55 |
| 115 Roma-Dinamarca | 0 / 25 | 0.97 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.83 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.80 | 31-33 |
| 113 General Prim-Versalles | 1 / 15 | 0.60 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.47 | 4-9 |
| 117 Londres-Nápoles | 1 / 28 | 0.44 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.39 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (32/33) a 114 (1/22)
2. Llevar **8 bicis** de 107-108 (57/57) a 116 (0/20)
3. Llevar **3 bicis** de 048 (8/9) a 113 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.236 | 0.083 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
