# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 14:07 (hora de Ciudad de México).

## Último pronóstico: 05/12 14:07 a 15:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.92 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.85 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 27 | 0.78 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.73 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.71 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.71 | 0.03 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.68 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 2 / 32 | 0.68 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (20/23) a 003 (1/30)
2. Llevar **9 bicis** de 555 (30/35) a 086 (0/17)
3. Llevar **12 bicis** de 098 (20/30) a 010 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1328 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
