## Avances del Día

### Integrante | Actividad Realizada

Aroa (Product Owner):  Avanzó en la base de la aplicación en Streamlit, estableciendo la estructura para mostrar resultados. También continúa el entrenamiento del modelo LightGBM.

María (Developer):  Entrenó el modelo XGBoost y analizó resultados para intentar mejorar la precisión.

Noe (Developer): Entrenó el modelo XGBoost junto con María, intentando optimizar hiperparámetros y evaluando distintas configuraciones. También se intentó mergear su rama al entorno Docker para probar ejecución unificada.

Mónica Gómez (Scrum Master):  Investigó la viabilidad del modelo MLP (Multi-Layer Perceptron) como alternativa, evaluando si se adapta al tipo de datos del proyecto.Integrante 

<hr data-start="1095" data-end="1098">
<h2 data-start="1100" data-end="1129"><strong data-start="1103" data-end="1129">Observaciones Técnicas</strong></h2>
<p data-start="1132" data-end="1178">La <strong data-start="1135" data-end="1177">precisión del modelo sigue baja (~14%)</strong>.</p>

</div></div>
<hr data-start="1095" data-end="1098">
<h2 data-start="1100" data-end="1129"><strong data-start="1103" data-end="1129">Observaciones Técnicas</strong></h2>
<ul data-start="1130" data-end="1616">
<li data-start="1130" data-end="1178">
<p data-start="1132" data-end="1178">La <strong data-start="1135" data-end="1177">precisión del modelo sigue baja (~14%)</strong>.</p>
</li>
<li data-start="1179" data-end="1475">
<p data-start="1181" data-end="1263">Se investigaron y probaron estrategias para mejorar el dataset y balancear clases:</p>
<ul data-start="1266" data-end="1475">
<li data-start="1266" data-end="1321">
<p data-start="1268" data-end="1321"><strong data-start="1268" data-end="1319">SMOTE (Oversampling basado en vecinos cercanos)</strong></p>
</li>
<li data-start="1324" data-end="1475">
<p data-start="1326" data-end="1475"><strong data-start="1326" data-end="1387">Class Weights (ponderación de clases en el entrenamiento)</strong><br data-start="1387" data-end="1390">
Hasta el momento, <strong data-start="1410" data-end="1474">ninguna ha logrado mejorar significativamente el rendimiento</strong>.</p>
</li>
</ul>
</li>
<li data-start="1476" data-end="1616">
<p data-start="1478" data-end="1616">Se realizó un intento de <strong data-start="1503" data-end="1554">integrar el trabajo de Noe al contenedor Docker</strong>, para verificar funcionamiento y compatibilidad del pipeline.</p>


Se da tiempo hasta el lunes de investigar si existe alguna manera de subir la prediccion.