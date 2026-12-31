# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 19:00 (hora de Ciudad de México).

## Último pronóstico: 30/12 18:59 a 19:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.5 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.98 | 13-19 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.98 | 12-16 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.97 | 25-29 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.94 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.92 | 23-26 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.83 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 21 / 23 | 0.00 | 0.80 | 18-23 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.68 | 14-20 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 112 (1/22)
2. Llevar **10 bicis** de 450 (29/29) a 085 (0/14)
3. Llevar **10 bicis** de 086 (16/16) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3120 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
