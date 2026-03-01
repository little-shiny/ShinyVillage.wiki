# WIP
## 1. Instalación de SQLite
* sqlite3.dll 
* Mono.Data.Sqlite.dll
* System.Data.dll

Repositorio [SQLite4Unity3d](https://github.com/codecoding/SQLite4Unity3d)

## 2. Estructura de la Base de Datos
* SaveSlots         → partidas/slots (nombre, fecha, jugador)
* Players           → datos del jugador (nombre, stats, etc.)
* Farms             → granjas de cada jugador
* FarmTiles         → tiles individuales de cada granja
* Inventory         → items del inventario del jugador

## 3. Arquitectura
<img width="367" height="716" alt="image" src="https://github.com/user-attachments/assets/c07db583-3f22-4a09-a584-cda9485b7f49" />

## 3. Flujos de datos
### Guardar partida
1. UI llama a SaveGameManager.SaveCurrentGame()
2. Manager recopila el estado actual del juego
3. Cada Repository construye la query SQL correspondiente
4. DatabaseManager ejecuta las queries con parámetros seguros
5. SQLite escribe los cambios en savegame.db
6. UI muestra confirmación al jugador
### Cargar partida
1. Menú llama a SaveGameManager.GetAllSaveSlots()
2. Se muestran los slots disponibles al jugador
3. El jugador selecciona un slot
4. SaveGameManager.LoadGame(slotId) es invocado
5. Cada Repository hace SELECT filtrando por slot_id
6. Los datos se devuelven como objetos C# (PlayerData, FarmData...)
7. El juego restaura el estado: posición, inventario, granjas...
### Nueva partida
1. UI llama a SaveGameManager.NewGame(slotName, playerName)
2. Se crea una fila en SaveSlots y se obtiene su ID
3. Se insertan datos por defecto: jugador con stats iniciales,
   granja inicial, inventario vacío o con items de inicio
4. CurrentSlotId queda establecido para el resto de la sesión

## 4. Por que esta eleccion ?

SQLite permite consultas relacionales, borrado en cascada y es mucho más robusto ante corrupción de datos que archivos JSON planos. Además escala bien si el juego crece en complejidad.

¿Por qué el patrón Repository?
Separa la lógica de juego del acceso a datos. Si en el futuro se quisiera cambiar SQLite por otra solución, solo habría que reescribir los repositorios sin tocar el resto del código.

¿Por qué Singleton para DatabaseManager y SaveGameManager?
Ambos necesitan persistir entre escenas y ser accesibles desde cualquier punto del juego sin necesidad de referencias explícitas. Son los únicos Singletons justificados en este sistema.