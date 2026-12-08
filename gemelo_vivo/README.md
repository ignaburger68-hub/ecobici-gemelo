# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 06:59 (hora de Ciudad de México).

## Último pronóstico: 08/12 06:59 a 07:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.80 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 2 / 18 | 0.70 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 6 / 16 | 0.58 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 13 | 0.56 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 6 / 15 | 0.00 | 0.50 | 8-15 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.48 | 20-28 |
| 116 Londres-Roma | 2 / 22 | 0.43 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.04 | 0.34 | 3-11 |
| 031 Hamburgo - Insurgentes | 3 / 34 | 0.29 | 0.00 | 0-9 |
| 117 Londres-Nápoles | 2 / 29 | 0.26 | 0.00 | 2-11 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 118 (6/15) a 041 (1/30)
2. Llevar **7 bicis** de 450 (28/29) a 086 (6/16)
3. Llevar **4 bicis** de 085 (9/12) a 114 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1514 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.215 | 0.093 |
| Persistencia | 0.216 | 0.079 |
| Persistencia 0/1 | 0.216 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
