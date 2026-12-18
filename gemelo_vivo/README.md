# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 17:15 (hora de Ciudad de México).

## Último pronóstico: 18/12 17:15 a 18:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 0.99 | 26-28 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.96 | 25-28 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.94 | 0.01 | 0-7 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.93 | 11-18 |
| 086 Sullivan-Insurgentes | 11 / 16 | 0.00 | 0.89 | 12-16 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 26 | 0.00 | 0.82 | 22-26 |
| 010 Reforma - Ramírez | 1 / 22 | 0.81 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 19 / 30 | 0.00 | 0.70 | 24-30 |
| 026 Reforma - Versalles | 3 / 11 | 0.58 | 0.03 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (20/20) a 010 (1/22)
2. Llevar **8 bicis** de 450 (27/28) a 085 (0/13)
3. Llevar **9 bicis** de 086 (11/16) a 041 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2259 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
