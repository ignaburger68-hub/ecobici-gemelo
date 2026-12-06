# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 15:47 (hora de Ciudad de México).

## Último pronóstico: 06/12 15:47 a 16:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.97 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 24-30 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 4-11 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.88 | 28-32 |
| 113 General Prim-Versalles | 1 / 15 | 0.80 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (31/32) a 115 (0/23)
2. Llevar **12 bicis** de 260 (21/21) a 003 (0/29)
3. Llevar **11 bicis** de 098 (30/30) a 020 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1407 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
