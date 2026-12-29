# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 19:08 (hora de Ciudad de México).

## Último pronóstico: 28/12 19:08 a 20:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.97 | 14-18 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.92 | 10-15 |
| 255 José Rosas Moreno-Guillermo  | 34 / 35 | 0.00 | 0.90 | 31-35 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.89 | 29-33 |
| 010 Reforma - Ramírez | 2 / 26 | 0.80 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 24 / 25 | 0.00 | 0.79 | 19-25 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.66 | 9-16 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.57 | 0.01 | 0-6 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.55 | 16-23 |
| 098 Emilio Dondé-Av. Balderas | 25 / 28 | 0.00 | 0.55 | 22-28 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (17/18) a 010 (2/26)
2. Llevar **18 bicis** de 255 (34/35) a 107-108 (6/55)
3. Llevar **7 bicis** de 086 (14/15) a 085 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2978 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
