# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 08:58 (hora de Ciudad de México).

## Último pronóstico: 02/01 08:58 a 09:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.7 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 12-18 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 260 Av. Juárez-Balderas | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 0 / 23 | 0.95 | 0.00 | 1-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.80 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.75 | 7-11 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.62 | 17-22 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.50 | 5-11 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.43 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.40 | 8-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (18/18) a 041 (1/24)
2. Llevar **5 bicis** de 012 (10/10) a 260 (0/15)
3. Llevar **8 bicis** de 116 (20/22) a 270 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3292 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
