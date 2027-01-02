# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 08:44 (hora de Ciudad de México).

## Último pronóstico: 02/01 08:44 a 09:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.7 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.98 | 12-18 |
| 107-108 Tolsa-Balderas | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.84 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.77 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 1 / 13 | 0.74 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.66 | 7-11 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.65 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.44 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (18/18) a 041 (1/24)
2. Llevar **5 bicis** de 012 (10/10) a 112 (1/21)
3. Llevar **6 bicis** de 026 (10/11) a 270 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3291 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
