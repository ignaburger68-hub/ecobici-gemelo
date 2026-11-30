# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 08:35 (hora de Ciudad de México).

## Último pronóstico: 30/11 08:35 a 09:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.98 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 3 / 29 | 0.98 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.95 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.94 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 12 | 0.94 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 115 (18/23) a 086 (1/14)
2. Llevar **16 bicis** de 107-108 (37/58) a 555 (1/30)
3. Llevar **9 bicis** de 117 (11/29) a 270 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

948 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.058 |
| Persistencia 0/1 | 0.237 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
