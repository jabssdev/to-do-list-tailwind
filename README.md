# 📝 To-Do List con Tailwind CSS v4

Un proyecto simple de **Lista de Tareas** (`To-Do List`) construido con **HTML simple** y estilizado completamente con **Tailwind CSS v4** (a través de la CLI). Este proyecto está enfocado en practicar la composición de utilidades y el flujo de trabajo de _build_ optimizado para producción.

---

## 🚀 Tecnologías Utilizadas

- **HTML5**
- **Tailwind CSS v4** (Implementado mediante su herramienta de línea de comandos: `@tailwindcss/cli`).
- **npm** para la gestión de scripts.

---

## ⚙️ Configuración e Instalación

Para poner en marcha el proyecto, solo necesitas instalar las dependencias de Node:

1. Clona el repositorio.
2. Abre la terminal en la raíz del proyecto.
3. Instala las dependencias:

   ```bash
   npm install
   ```

---

## ▶️ Uso y Scripts

Hemos configurado dos comandos clave en `package.json` para facilitar el trabajo:

### 1. Modo Desarrollo (`--watch`)

Este comando genera el CSS y se queda observando tus archivos HTML para regenerar el CSS automáticamente con cada cambio.

```bash
npm run tailwind
```

### 2. Modo Producción (`--minify`)

Este comando es crucial antes de subir a producción. Genera el CSS final, realizando la optimización (eliminando el CSS no utilizado, o Purge/Tree-Shaking) y minificando el archivo.

```bash
npm run tailwind:build
```
