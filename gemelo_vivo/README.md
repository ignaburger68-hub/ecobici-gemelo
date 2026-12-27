# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 15:03 (hora de Ciudad de México).

## Último pronóstico: 27/12 15:03 a 16:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.96 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.96 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.90 | 28-31 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.90 | 29-33 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.77 | 13-17 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.62 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 22 / 25 | 0.00 | 0.57 | 18-25 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (28/28) a 256 (0/22)
2. Llevar **7 bicis** de 260 (21/21) a 012 (0/12)
3. Llevar **7 bicis** de 048 (10/10) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2889 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
