# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 18:16 (hora de Ciudad de México).

## Último pronóstico: 29/12 18:15 a 19:15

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
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.99 | 26-32 |
| 112 Av. Morelos-Abraham González | 22 / 22 | 0.00 | 0.99 | 16-22 |
| 115 Roma-Dinamarca | 0 / 23 | 0.97 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.97 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.87 | 9-15 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.82 | 29-33 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.71 | 5-10 |
| 450 Ramos Arizpe- Av México Teno | 22 / 27 | 0.00 | 0.71 | 20-27 |
| 026 Reforma - Versalles | 2 / 14 | 0.64 | 0.01 | 0-8 |
| 003 Reforma - Insurgentes | 25 / 30 | 0.00 | 0.53 | 22-30 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (31/32) a 115 (0/23)
2. Llevar **20 bicis** de 029 (28/33) a 255 (0/33)
3. Llevar **12 bicis** de 112 (22/22) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3046 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
