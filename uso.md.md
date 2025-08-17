
# 📄 uso.md

### Ejecución

Para iniciar la aplicación, ejecuta:

```bash
streamlit run app.py
```

La aplicación se abrirá en el navegador en `http://localhost:8501`.

### Uso de la interfaz

1. Selecciona el **tipo de auto**.
2. Selecciona el **combustible**.
3. Ajusta el **consumo mínimo (km/L)**.
4. Ingresa el **precio máximo**.
5. Ingresa la **capacidad mínima del maletero (L)**.
6. Haz clic en **Recomendar**.

Si no hay autos disponibles, se muestra una advertencia. De lo contrario, se listan en una tabla ordenados por **puntaje de similitud**.

---