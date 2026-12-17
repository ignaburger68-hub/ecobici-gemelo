# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 06:59 (hora de Ciudad de México).

## Último pronóstico: 17/12 06:58 a 07:58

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
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.71 | 5-9 |
| 010 Reforma - Ramírez | 17 / 22 | 0.00 | 0.62 | 12-21 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.61 | 11-19 |
| 008 Reforma - General Prim | 1 / 16 | 0.43 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.42 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.35 | 0.04 | 1-10 |
| 116 Londres-Roma | 2 / 21 | 0.35 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 32 / 34 | 0.00 | 0.33 | 25-33 |
| 270 De la República-Ponciano Arr | 26 / 30 | 0.00 | 0.30 | 21-29 |
| 555 Ribera de San Cosme - Insurg | 17 / 34 | 0.23 | 0.00 | 0-15 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 010 (17/22) a 555 (17/34)
2. Llevar **4 bicis** de 048 (8/9) a 116 (2/21)
3. Llevar **6 bicis** de 260 (20/21) a 114 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2144 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
