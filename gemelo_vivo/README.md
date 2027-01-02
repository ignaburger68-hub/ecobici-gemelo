# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 06:36 (hora de Ciudad de México).

## Último pronóstico: 02/01 06:36 a 07:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.0 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 1.00 | 9-11 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.99 | 9-10 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 0 / 23 | 0.97 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.42 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.33 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.20 | 10-13 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.12 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 4 / 33 | 0.05 | 0.00 | 2-9 |
| 119 Turín-Abraham González | 3 / 26 | 0.05 | 0.00 | 1-4 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (11/11) a 010 (0/25)
2. Llevar **5 bicis** de 012 (10/10) a 041 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3283 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
