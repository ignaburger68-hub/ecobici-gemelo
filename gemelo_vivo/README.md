# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 22:33 (hora de Ciudad de México).

## Último pronóstico: 13/12 22:33 a 23:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 16 / 16 | 0.00 | 0.97 | 12-16 |
| 041 Reforma - Av. de la Repúblic | 1 / 21 | 0.84 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 2 / 24 | 0.48 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.33 | 10-14 |
| 026 Reforma - Versalles | 3 / 11 | 0.28 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 4 / 26 | 0.24 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.17 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 6 / 8 | 0.01 | 0.14 | 3-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (15/15) a 086 (0/14)
2. Llevar **8 bicis** de 020 (16/16) a 041 (1/21)
3. Llevar **7 bicis** de 085 (12/14) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1925 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
