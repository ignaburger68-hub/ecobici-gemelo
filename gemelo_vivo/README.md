# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 17:33 (hora de Ciudad de México).

## Último pronóstico: 29/12 17:33 a 18:33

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
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 7-9 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 13-19 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.96 | 17-22 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.95 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.95 | 12-15 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.92 | 32-36 |
| 003 Reforma - Insurgentes | 27 / 29 | 0.00 | 0.89 | 26-29 |
| 450 Ramos Arizpe- Av México Teno | 22 / 28 | 0.00 | 0.77 | 24-28 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.66 | 16-21 |
| 026 Reforma - Versalles | 11 / 14 | 0.00 | 0.64 | 7-14 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (33/36) a 255 (0/33)
2. Llevar **11 bicis** de 086 (13/15) a 119 (3/26)
3. Llevar **8 bicis** de 048 (9/9) a 010 (3/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3043 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
