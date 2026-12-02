# Buzzy El Multiconcurso – actualizaciones Android

El juego lee `version.json` de este repositorio al abrir el menú.

## Publicar una versión nueva
1. En Godot sube *Version Code* (p. ej. 1 → 2) y *Version Name* (1.0.1) en la exportación de Android, firmando con `buzzy.keystore`.
2. Exporta el APK como **`Buzzy_El_Multiconcurso.apk`**.
3. Aquí en GitHub: **Releases → Draft a new release**, etiqueta `v1.0.1`, adjunta el APK y pulsa *Publish release*.
4. Edita `version.json` (lápiz ✏️): pon el mismo `version_code`, `version_name` y las `notas`. *Commit changes*.

Los móviles verán el aviso en unos minutos (GitHub tarda hasta ~5 min en refrescar).
