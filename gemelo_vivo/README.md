# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 05:38 (hora de Ciudad de México).

## Último pronóstico: 12/12 22:47 a 23:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.98 | 18-21 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.65 | 12-15 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.45 | 21-23 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.39 | 7-10 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.20 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 33 | 0.05 | 0.00 | 2-8 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.04 | 0.00 | 2-6 |
| 115 Roma-Dinamarca | 4 / 25 | 0.03 | 0.00 | 2-5 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (15/15) a 026 (0/14)
2. Llevar **6 bicis** de 086 (14/15) a 041 (3/29)
3. Llevar **7 bicis** de 116 (21/21) a 555 (4/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1859 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
