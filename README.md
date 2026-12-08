# 🎨 Informática Gráfica

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2022/23**

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?logo=opengl&logoColor=white)

Prácticas 4 y 5 de Informática Gráfica: visualización de modelos 3D con OpenGL, iluminación, un modelo jerárquico animado y selección con el ratón.

<div align="center">
<img src="https://github.com/juanantms/IG/assets/156519758/ee3b80c2-4fff-46be-882f-8e4ad8eafbb0" width="420" alt="Modelo jerárquico de un AT-ST">
<br><sub>Modelo jerárquico de un AT-ST construido con primitivas</sub>
</div>

## 📚 Prácticas

| Práctica | Contenido |
| --- | --- |
| [**P4 · Iluminación**](P4) | Sombreado plano y suavizado de Gouraud, luces con rotación interactiva y modelo jerárquico animado |
| [**P5 · Interacción con el ratón**](P5) | Selección de partes del modelo jerárquico con clic, cámara orbital y zoom con la rueda |

**Lo que incluyen:**

- **Objetos:** carga de modelos PLY (como el busto de Beethoven), objetos por revolución (vasija, cilindro, cono), por extrusión y primitivas (cubo, pirámide).
- **Modos de dibujo:** vértices, aristas, sólido de un color y de varios colores.
- **Modelo jerárquico de un AT-ST:** cuerpo, cabeza y torretas articuladas, cada pieza con sus propios grados de libertad, y una animación completa.

## 🚀 Ejecución

```bash
cd P4/P4          # o P5/practica5
make
./practica_objetos_B3 beethoven     # en P5: ./practica_objetos_B5 beethoven
```

### Controles

| Tecla | Acción |
| --- | --- |
| `O` `R` `P` `A` `L` `X` `C` `N` | Beethoven, vasija, pirámide, excavadora, cilindro, extrusión, cubo, cono |
| `1` `2` `3` `4` | Vértices, aristas, un color, varios colores |
| `5` `6` | Iluminación plana / Gouraud *(P4)* |
| `I` `Y` `U` | Activar y rotar la segunda luz *(P4)* |
| `S` | Seleccionar el AT-ST |
| `F1`–`F8` | Mover cabeza y torretas del AT-ST |
| `F9` | Animación |
| `RePag` / `AvPag` | Zoom *(P4)* |
| `Q` | Salir |

En la P5, además: **clic izquierdo** para seleccionar piezas, **clic derecho** mantenido para mover la cámara y **rueda** para el zoom.
