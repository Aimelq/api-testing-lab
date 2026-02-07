
## 🚀 Cómo Usar

1. **Importar la colección en Insomnia:**
   - Descarga `API-Testing-Lab-Collection.json`
   - En Insomnia: File → Import → From File
   - Selecciona el archivo JSON

2. **Ejecutar pruebas:**
   - Selecciona cualquier request en la colección
   - Click en "Send" para ejecutar
   - Verifica status code y respuesta JSON

3. **Explorar endpoints:**
   - **JSONPlaceholder:** Posts, usuarios, comentarios
   - **GitHub API:** Usuarios, repositorios públicos

## 📊 Casos de Prueba Ejemplo

| Endpoint | Método | Status Esperado | Validaciones |
|----------|--------|-----------------|--------------|
| `/posts` | GET | 200 OK | JSON con 100 items, estructura correcta |
| `/posts/1` | GET | 200 OK | Campos: userId, id, title, body |
| `/posts` | POST | 201 Created | Body JSON requerido, retorna ID nuevo |
| `/posts/1` | PUT | 200 OK | Actualiza todos los campos |
| `/posts/1` | DELETE | 200 OK | Eliminación simulada |

## 🎯 Objetivos de Aprendizaje

- Configurar y organizar colecciones en Insomnia
- Diseñar casos de prueba para APIs RESTful
- Validar respuestas HTTP (status codes, headers, body)
- Trabajar con diferentes métodos HTTP
- Documentar procesos de testing

## 📝 Notas

- Las APIs utilizadas son públicas y no requieren autenticación
- JSONPlaceholder no persiste cambios reales (solo simula)
- Este proyecto es educativo y parte de formación en QA/testing

---

**👩‍💻 Desarrollado por:** [Aimel Quijada](https://github.com/Aimelq)  
