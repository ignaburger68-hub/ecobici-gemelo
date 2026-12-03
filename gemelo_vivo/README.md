# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 20:30 (hora de Ciudad de México).

## Último pronóstico: 02/12 20:30 a 21:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 0 / 27 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.01 | 0.97 | 7-14 |
| 263 Sadi Carnot - Gómez Farias | 26 / 27 | 0.00 | 0.95 | 25-27 |
| 555 Ribera de San Cosme - Insurg | 26 / 26 | 0.00 | 0.92 | 13-25 |
| 115 Roma-Dinamarca | 1 / 20 | 0.91 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 21 / 22 | 0.00 | 0.91 | 17-22 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 263 (26/27) a 115 (1/20)
2. Llevar **15 bicis** de 450 (28/28) a 031 (0/27)
3. Llevar **8 bicis** de 098 (28/28) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1140 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
