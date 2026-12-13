# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 21:50 (hora de Ciudad de México).

## Último pronóstico: 12/12 21:50 a 22:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 026 Reforma - Versalles | 1 / 14 | 0.62 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.00 | 0.55 | 10-14 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.36 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.14 | 0.00 | 1-8 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.06 | 19-22 |
| 260 Av. Juárez-Balderas | 14 / 19 | 0.00 | 0.05 | 12-17 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 115 (0/25)
2. Llevar **6 bicis** de 113 (15/15) a 026 (1/14)
3. Llevar **6 bicis** de 116 (21/21) a 041 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1851 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
