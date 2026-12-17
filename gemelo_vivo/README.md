# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 06:44 (hora de Ciudad de México).

## Último pronóstico: 17/12 06:44 a 07:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.75 | 25-30 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.65 | 5-9 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.49 | 19-25 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.48 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.47 | 13-20 |
| 115 Roma-Dinamarca | 1 / 22 | 0.39 | 0.00 | 1-8 |
| 107-108 Tolsa-Balderas | 55 / 57 | 0.00 | 0.36 | 44-55 |
| 116 Londres-Roma | 2 / 21 | 0.35 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 31 / 33 | 0.00 | 0.34 | 26-32 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (29/30) a 008 (0/16)
2. Llevar **4 bicis** de 048 (8/9) a 114 (2/19)
3. Llevar **6 bicis** de 260 (20/21) a 116 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2143 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
