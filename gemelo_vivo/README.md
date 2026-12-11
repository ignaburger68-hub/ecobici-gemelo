# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 12:36 (hora de Ciudad de México).

## Último pronóstico: 11/12 12:35 a 13:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.99 | 0.00 | 0-5 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.96 | 12-19 |
| 048 Independencia - Azueta | 1 / 8 | 0.90 | 0.01 | 0-4 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.82 | 16-21 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.81 | 11-15 |
| 450 Ramos Arizpe- Av México Teno | 1 / 26 | 0.68 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 11 / 12 | 0.01 | 0.68 | 6-12 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.56 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.52 | 9-18 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (20/21) a 041 (0/30)
2. Llevar **8 bicis** de 116 (19/19) a 086 (0/12)
3. Llevar **5 bicis** de 113 (14/15) a 048 (1/8)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1752 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
