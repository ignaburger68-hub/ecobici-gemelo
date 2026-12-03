# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 19:48 (hora de Ciudad de México).

## Último pronóstico: 02/12 19:48 a 20:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 26 / 26 | 0.00 | 1.00 | 25-26 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 27-28 |
| 555 Ribera de San Cosme - Insurg | 24 / 24 | 0.00 | 1.00 | 19-24 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 270 De la República-Ponciano Arr | 22 / 22 | 0.00 | 1.00 | 18-22 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 6-9 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 17 / 18 | 0.00 | 0.96 | 14-18 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (24/24) a 114 (1/18)
2. Llevar **11 bicis** de 260 (14/14) a 020 (0/16)
3. Llevar **13 bicis** de 450 (28/28) a 116 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1137 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.063 |
| Persistencia 0/1 | 0.240 | 0.063 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
