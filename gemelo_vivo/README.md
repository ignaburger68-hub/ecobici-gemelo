# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 19:50 (hora de Ciudad de México).

## Último pronóstico: 22/12 19:50 a 20:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.94 | 24-31 |
| 048 Independencia - Azueta | 7 / 8 | 0.00 | 0.91 | 6-8 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.86 | 22-32 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.85 | 12-17 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.82 | 21-26 |
| 010 Reforma - Ramírez | 2 / 21 | 0.58 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 23 / 30 | 0.00 | 0.52 | 22-30 |
| 116 Londres-Roma | 16 / 19 | 0.01 | 0.48 | 9-18 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.43 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (31/33) a 118 (0/17)
2. Llevar **10 bicis** de 086 (15/17) a 010 (2/21)
3. Llevar **5 bicis** de 048 (7/8) a 085 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2554 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.108 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
