# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 17:35 (hora de Ciudad de México).

## Último pronóstico: 14/12 17:35 a 18:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 048 Independencia - Azueta | 7 / 7 | 0.04 | 1.00 | 4-7 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.98 | 26-32 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.98 | 10-17 |
| 008 Reforma - General Prim | 0 / 17 | 0.96 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.01 | 0.95 | 6-13 |
| 112 Av. Morelos-Abraham González | 20 / 21 | 0.00 | 0.93 | 16-21 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.89 | 17-23 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (20/20) a 115 (2/22)
2. Llevar **17 bicis** de 555 (33/33) a 010 (1/23)
3. Llevar **11 bicis** de 450 (30/30) a 008 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1975 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
