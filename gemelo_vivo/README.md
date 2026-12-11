# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 22:20 (hora de Ciudad de México).

## Último pronóstico: 10/12 22:20 a 23:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 026 Reforma - Versalles | 0 / 10 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.99 | 5-8 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 086 Sullivan-Insurgentes | 9 / 10 | 0.01 | 0.92 | 5-10 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.87 | 26-28 |
| 031 Hamburgo - Insurgentes | 2 / 32 | 0.81 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.77 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (30/30) a 031 (2/32)
2. Llevar **6 bicis** de 086 (9/10) a 026 (0/10)
3. Llevar **14 bicis** de 450 (27/28) a 115 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1722 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
