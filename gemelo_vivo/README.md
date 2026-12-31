# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 19:14 (hora de Ciudad de México).

## Último pronóstico: 30/12 19:14 a 20:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.5 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 555 Ribera de San Cosme - Insurg | 30 / 32 | 0.00 | 0.98 | 25-32 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.98 | 14-19 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.94 | 23-30 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.91 | 22-29 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.89 | 18-21 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.88 | 30-33 |
| 256 Gómez Farías-Sadi Carnot | 20 / 23 | 0.00 | 0.56 | 17-23 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (30/32) a 118 (0/18)
2. Llevar **10 bicis** de 086 (16/16) a 085 (0/14)
3. Llevar **15 bicis** de 029 (31/33) a 119 (5/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3121 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
