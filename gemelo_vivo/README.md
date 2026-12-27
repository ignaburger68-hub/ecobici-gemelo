# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 14:49 (hora de Ciudad de México).

## Último pronóstico: 27/12 14:49 a 15:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.96 | 0.01 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 24 / 25 | 0.00 | 0.91 | 21-25 |
| 270 De la República-Ponciano Arr | 25 / 28 | 0.00 | 0.88 | 25-28 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.86 | 11-14 |
| 020 Reforma- Río Támesis | 15 / 17 | 0.00 | 0.70 | 13-17 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.59 | 10-15 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (21/21) a 263 (2/29)
2. Llevar **10 bicis** de 029 (33/33) a 008 (1/16)
3. Llevar **12 bicis** de 270 (25/28) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2888 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
