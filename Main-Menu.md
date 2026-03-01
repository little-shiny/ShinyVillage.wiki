MainMenuManager.cs es el controlador central. Habla solo con SaveGameManager (nunca directamente con los repositorios), siguiendo la misma arquitectura que ya tienes:
MainMenuManager
    └── SaveGameManager.Instance
            ├── SaveSlotRepository  → BD: crear/leer/borrar slots
            └── PlayerRepository    → BD: datos del jugador
SaveSlotUI.cs es el prefab de cada fila de partida. Recibe sus datos desde MainMenuManager.RefrescarListaPartidas() y delega los clics de botón de vuelta al manager.
 FLUJO:
//   1. El jugador ve la pantalla principal con dos opciones:
//      "Nueva Partida" y "Cargar Partida"
//   2. Al pulsar "Nueva Partida" → aparece un panel con un InputField
//      para introducir el nombre del jugador y el nombre de la partida
//   3. Al pulsar "Cargar Partida" → aparece un panel con la lista de
//      partidas guardadas (instanciadas dinámicamente con SaveSlotUI)
//   4. Al pulsar "Cargar" en un slot → carga esa partida y cambia de escena
//   5. Al pulsar "Borrar" en un slot → elimina la partida de la BD y
//      refresca la lista