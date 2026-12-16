# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 13:22 (hora de Ciudad de México).

## Último pronóstico: 16/12 13:22 a 14:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 12-19 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 010 Reforma - Ramírez | 1 / 23 | 0.91 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.84 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 12 | 0.78 | 0.00 | 0-5 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.70 | 14-22 |
| 263 Sadi Carnot - Gómez Farias | 3 / 29 | 0.52 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (19/19) a 041 (0/26)
2. Llevar **11 bicis** de 114 (20/20) a 010 (1/23)
3. Llevar **10 bicis** de 116 (20/22) a 256 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2099 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
