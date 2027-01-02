# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 07:47 (hora de Ciudad de México).

## Último pronóstico: 02/01 07:47 a 08:47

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
| 112 Av. Morelos-Abraham González | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.98 | 8-11 |
| 107-108 Tolsa-Balderas | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.51 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 2 / 26 | 0.49 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.47 | 9-13 |
| 260 Av. Juárez-Balderas | 2 / 13 | 0.45 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.34 | 12-18 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.28 | 5-10 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (10/10) a 112 (0/21)
2. Llevar **6 bicis** de 085 (11/11) a 041 (3/24)
3. Llevar **6 bicis** de 113 (11/13) a 119 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3287 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
