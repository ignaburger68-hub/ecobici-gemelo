# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 08:25 (hora de Ciudad de México).

## Último pronóstico: 09/12 08:25 a 09:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 9 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 11 / 11 | 0.01 | 0.99 | 4-11 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 18 | 0.92 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.90 | 0.00 | 3-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (24/29) a 270 (0/27)
2. Llevar **11 bicis** de 026 (11/11) a 259 (0/21)
3. Llevar **12 bicis** de 118 (13/16) a 450 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1592 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
