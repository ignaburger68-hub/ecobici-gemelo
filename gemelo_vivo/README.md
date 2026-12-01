# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 19:30 (hora de Ciudad de México).

## Último pronóstico: 30/11 19:30 a 20:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.76** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.98 | 28-34 |
| 008 Reforma - General Prim | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 0 / 28 | 0.96 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.91 | 0.01 | 1-10 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.90 | 7-11 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.86 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 53 / 55 | 0.00 | 0.84 | 50-55 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (20/20) a 117 (0/28)
2. Llevar **13 bicis** de 555 (34/34) a 118 (1/18)
3. Llevar **9 bicis** de 450 (30/30) a 008 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

994 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
