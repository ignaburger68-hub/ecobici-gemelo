# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 29/12 17:47 a 18:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.93 | 26-28 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.92 | 6-10 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.83 | 16-22 |
| 119 Turín-Abraham González | 1 / 25 | 0.75 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.53 | 28-36 |
| 010 Reforma - Ramírez | 2 / 26 | 0.53 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 12 / 19 | 0.00 | 0.52 | 12-19 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.49 | 0.00 | 1-12 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 450 (26/28) a 255 (0/33)
2. Llevar **11 bicis** de 086 (15/15) a 119 (1/25)
3. Llevar **7 bicis** de 048 (9/10) a 041 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3044 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
