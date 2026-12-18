# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 18:26 (hora de Ciudad de México).

## Último pronóstico: 17/12 18:26 a 19:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 15 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 1.00 | 31-33 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.99 | 27-29 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 029 Reforma - Bucareli | 27 / 32 | 0.00 | 0.94 | 30-32 |
| 048 Independencia - Azueta | 4 / 8 | 0.03 | 0.88 | 5-8 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.78 | 13-21 |
| 012 Río Lerma - Villalongín | 10 / 11 | 0.05 | 0.77 | 2-10 |
| 118 Liverpool-Dinamarca | 2 / 16 | 0.67 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 16 / 28 | 0.00 | 0.66 | 22-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/33) a 255 (2/32)
2. Llevar **20 bicis** de 270 (27/29) a 107-108 (17/56)
3. Llevar **12 bicis** de 260 (18/18) a 118 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2192 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
