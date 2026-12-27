# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 19:04 (hora de Ciudad de México).

## Último pronóstico: 26/12 19:03 a 20:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 13 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.95 | 0.00 | 1-15 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.76 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 24 | 0.66 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.56 | 11-14 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.50 | 10-14 |
| 008 Reforma - General Prim | 2 / 17 | 0.43 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 9 / 13 | 0.01 | 0.38 | 6-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (21/21) a 118 (0/19)
2. Llevar **8 bicis** de 113 (11/14) a 041 (0/29)
3. Llevar **7 bicis** de 020 (14/20) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2835 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
