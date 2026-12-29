# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 29/12 17:18 a 18:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 12 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.99 | 12-15 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.97 | 13-19 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.92 | 32-36 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.91 | 18-22 |
| 003 Reforma - Insurgentes | 25 / 30 | 0.00 | 0.51 | 22-30 |
| 259 Tómas Alva Edison-Ponciano A | 16 / 23 | 0.00 | 0.48 | 16-23 |
| 260 Av. Juárez-Balderas | 12 / 21 | 0.00 | 0.40 | 13-21 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.39 | 0.00 | 1-9 |
| 450 Ramos Arizpe- Av México Teno | 19 / 28 | 0.00 | 0.37 | 20-28 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 086 (14/15) a 255 (2/33)
2. Llevar **17 bicis** de 031 (33/36) a 263 (3/29)
3. Llevar **8 bicis** de 048 (10/10) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3042 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
