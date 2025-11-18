# Avances del Día

## Revisión de Pull Requests

* Se revisaron las dos PRs pendientes en el repositorio y ambas fueron evaluadas como correctas, limpias y listas para integrar.

* Se autorizó su merge a la rama principal del proyecto.

* Preparación de Materiales del Proyecto

* Se generó la diapositiva / presentación oficial del proyecto para la instancia académica o de revisión.

### Incidente Técnico Identificado

Durante el trabajo con el modelo tabular, se detectó un problema crítico:

Por error, ChatGPT introdujo datos sintéticos en el entrenamiento del modelo, lo que generó una precisión artificialmente alta (≈27%).

Este comportamiento pasó desapercibido debido al cansancio y carga de trabajo, detectándose solo al integrar el modelo con Streamlit.

Tras rehacer los experimentos con el dataset real, no fue posible reproducir dichos resultados.

La situación fue comunicada transparentemente al equipo, y se corrigió el flujo de trabajo.

## Modelo Reconstruido Correctamente

Se creó y subió un nuevo modelo válido, entrenado únicamente con datos reales:

Precisión: ~14,38%

Recall (Test): 90%

Recall (Modelo final guardado): 96% (48/50)

Precisión final: 11,6%

Overfitting: < 5% (diferencia entre train y test casi inexistente)

Este modelo fue integrado con Streamlit y se inició la fase de tests funcionales sobre la app.

## Otros avances

Se revisaron métricas previas del resto del equipo para comparar desempeño.

Se acordó que, si los modelos de otros desarrolladores ofrecen métricas comparables o mejores, también serán integrados en Streamlit para presentarlos todos en la demo.

El modelo del dataset de imágenes avanza correctamente y muestra señales de buen funcionamiento.