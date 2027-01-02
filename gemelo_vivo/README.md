# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 08:15 (hora de Ciudad de México).

## Último pronóstico: 02/01 08:15 a 09:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.98 | 6-10 |
| 107-108 Tolsa-Balderas | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.79 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 26 | 0.77 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.58 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.58 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.56 | 9-13 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.55 | 12-18 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (10/10) a 041 (2/24)
2. Llevar **7 bicis** de 020 (17/18) a 260 (0/13)
3. Llevar **6 bicis** de 085 (11/11) a 270 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3289 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
