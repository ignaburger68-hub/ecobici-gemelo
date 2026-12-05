# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 14:36 (hora de Ciudad de México).

## Último pronóstico: 05/12 14:36 a 15:36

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
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.90 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.85 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 26 | 0.82 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.76 | 0.01 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.64 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.63 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.59 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.47 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (32/34) a 010 (0/26)
2. Llevar **12 bicis** de 114 (19/22) a 041 (2/31)
3. Llevar **8 bicis** de 260 (16/20) a 003 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1330 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
