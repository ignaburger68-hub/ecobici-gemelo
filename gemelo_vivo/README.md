# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 06:16 (hora de Ciudad de México).

## Último pronóstico: 17/12 06:16 a 07:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.98 | 0.00 | 2-9 |
| 255 José Rosas Moreno-Guillermo  | 32 / 33 | 0.00 | 0.49 | 28-33 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.48 | 15-21 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.48 | 19-24 |
| 113 General Prim-Versalles | 2 / 12 | 0.28 | 0.00 | 1-6 |
| 116 Londres-Roma | 2 / 21 | 0.28 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (30/30) a 008 (0/16)
2. Llevar **4 bicis** de 048 (9/9) a 118 (0/17)
3. Llevar **9 bicis** de 010 (12/23) a 116 (2/21)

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
