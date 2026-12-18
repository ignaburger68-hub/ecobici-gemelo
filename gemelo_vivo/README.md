# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 21:03 (hora de Ciudad de México).

## Último pronóstico: 17/12 21:03 a 22:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 041 Reforma - Av. de la Repúblic | 26 / 26 | 0.00 | 0.99 | 22-26 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 11-16 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 8 | 0.00 | 0.91 | 6-8 |
| 115 Roma-Dinamarca | 2 / 23 | 0.84 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 27 / 33 | 0.00 | 0.81 | 29-33 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.80 | 18-23 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (19/19) a 115 (2/23)
2. Llevar **17 bicis** de 450 (29/29) a 010 (4/27)
3. Llevar **11 bicis** de 029 (33/33) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2203 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.195 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
