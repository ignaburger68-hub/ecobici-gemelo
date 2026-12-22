# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 18:04 (hora de Ciudad de México).

## Último pronóstico: 21/12 18:04 a 19:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.98 | 28-29 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.97 | 8-10 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.89 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 3 / 19 | 0.83 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 17 / 27 | 0.00 | 0.83 | 23-27 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.72 | 12-18 |
| 255 José Rosas Moreno-Guillermo  | 3 / 33 | 0.44 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 450 (27/29) a 114 (3/19)
2. Llevar **14 bicis** de 260 (18/18) a 118 (1/18)
3. Llevar **20 bicis** de 029 (29/29) a 255 (3/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2476 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
