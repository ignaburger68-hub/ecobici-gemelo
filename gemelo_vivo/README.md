# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 18:01 (hora de Ciudad de México).

## Último pronóstico: 29/12 18:01 a 19:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 22 / 22 | 0.00 | 0.97 | 18-22 |
| 555 Ribera de San Cosme - Insurg | 29 / 33 | 0.00 | 0.93 | 28-33 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.89 | 5-9 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.89 | 9-15 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 1-8 |
| 450 Ramos Arizpe- Av México Teno | 22 / 27 | 0.00 | 0.75 | 22-27 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.68 | 28-33 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.65 | 15-22 |
| 119 Turín-Abraham González | 2 / 25 | 0.57 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/33) a 255 (0/33)
2. Llevar **14 bicis** de 450 (22/27) a 010 (1/26)
3. Llevar **13 bicis** de 029 (28/33) a 119 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3045 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
