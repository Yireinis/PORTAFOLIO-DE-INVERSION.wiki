# Arquitectura y UML

<img width="1323" height="1512" alt="a951685e-9393-4384-9295-d476001d6bdb" src="https://github.com/user-attachments/assets/aa95ac34-1ce5-4c67-be97-37a637e345bd" />


- `Activo` es la clase base; `Accion`, `CDT` y `Bono` la extienden y `TES` extiende a `Bono`
  (cada una calcula su `valor_actual`).
- `Portafolio` agrupa los activos y consolida resultados; delega las fórmulas en `Calculadora`.
- `Almacenamiento` persiste en JSON; `Interfaz` (Tkinter) solo presenta y delega en `Portafolio`.
- El diagrama se regenera con `python docs/generar_uml.py`.