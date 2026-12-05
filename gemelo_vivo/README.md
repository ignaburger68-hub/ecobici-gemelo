# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 16:16 (hora de Ciudad de México).

## Último pronóstico: 05/12 16:15 a 17:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.03 | 0.97 | 4-11 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.96 | 13-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.89 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.80 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.80 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 24 | 0.76 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 041 (1/30)
2. Llevar **6 bicis** de 048 (11/11) a 085 (0/14)
3. Llevar **9 bicis** de 114 (21/23) a 112 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1337 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
