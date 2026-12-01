# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 19:58 (hora de Ciudad de México).

## Último pronóstico: 30/11 19:58 a 20:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.91 | 17-21 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.89 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.87 | 26-30 |
| 114 Lucerna-Abraham González | 2 / 21 | 0.80 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.79 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 12 | 0.70 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.69 | 26-34 |
| 115 Roma-Dinamarca | 1 / 22 | 0.69 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (20/21) a 041 (0/30)
2. Llevar **12 bicis** de 555 (31/34) a 118 (1/18)
3. Llevar **12 bicis** de 450 (29/30) a 114 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

996 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
