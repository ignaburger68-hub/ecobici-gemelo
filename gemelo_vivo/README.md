# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 14:50 (hora de Ciudad de México).

## Último pronóstico: 05/12 14:50 a 15:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 31 | 0.98 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 36 | 0.94 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.90 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 11 | 0.89 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.86 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.80 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.65 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (19/23) a 041 (0/31)
2. Llevar **10 bicis** de 260 (18/20) a 010 (0/26)
3. Llevar **12 bicis** de 555 (28/34) a 031 (1/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1331 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
