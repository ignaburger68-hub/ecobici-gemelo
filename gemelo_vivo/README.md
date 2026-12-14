# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 22:19 (hora de Ciudad de México).

## Último pronóstico: 13/12 22:19 a 23:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 21 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 24 | 0.45 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 26 / 28 | 0.00 | 0.32 | 23-28 |
| 020 Reforma- Río Támesis | 14 / 16 | 0.00 | 0.22 | 11-15 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.14 | 10-13 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.13 | 13-19 |
| 026 Reforma - Versalles | 4 / 11 | 0.12 | 0.00 | 1-5 |
| 098 Emilio Dondé-Av. Balderas | 23 / 28 | 0.00 | 0.09 | 22-27 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 041 (0/21)
2. Llevar **8 bicis** de 029 (26/28) a 086 (0/14)
3. Llevar **6 bicis** de 020 (14/16) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1924 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
