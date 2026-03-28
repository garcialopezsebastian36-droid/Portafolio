# 🚀 Mi Portafolio - Desarrollador de Software

Portafolio profesional de desarrollador en primer semestre de carrera. Construido con **HTML5, CSS3 y JavaScript vanilla** sin dependencias externas.

**Sitio Publicado**: Hosting Privado

## ✨ Características

- 🎨 **Diseño Responsivo** - Funciona perfecto en móvil, tablet y desktop
- 🌙 **Tema Oscuro Profesional** - Interfaces modernas y atractivas
- ⚡ **Rendimiento Optimizado** - Carga rápida sin librerías pesadas
- 🎯 **Navegación Inteligente** - Scroll suave y menú adaptable
- 📊 **Secciones Completas**:
  - Presentación (Hero Section)
  - Sobre mí con estadísticas animadas
  - Galería de proyectos con imágenes
  - Habilidades con barras de progreso
  - Formulario de contacto funcional
- 📱 **Menú Hamburguesa** - Interactivo en dispositivos móviles
- ✉️ **Integración Formspree** - Recibe emails de contactos
- 🎭 **Animaciones Modernas** - Transiciones suaves y efectos visuales

## 📁 Estructura del Proyecto

```
Portafolio/
├── index.html              # Estructura HTML
├── styles.css              # Estilos y variables de color
├── script.js               # JavaScript para interactividad
├── img/                    # Carpeta de imágenes de proyectos
│   ├── proyecto1.png
│   ├── proyecto2.png
│   └── proyecto3.png
└── README.md               # Documentación del proyecto
```

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Diseño responsivo con Grid y Flexbox
- **JavaScript Vanilla** - Interactividad sin dependencias
- **Formspree** - Sistema de contacto sin backend

## 🚀 Desarrollo Local

### Requisitos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Python 3 (opcional, para servidor local)
- Editor de código (VS Code, Sublime Text, etc.)

### Pasos para Editar Localmente

1. **Abre los archivos en tu editor**
   - Abre la carpeta del proyecto en tu editor preferido

2. **Edita según necesites**
   - `index.html` - Contenido y estructura
   - `styles.css` - Estilos y colores
   - `script.js` - Interactividad
   - `img/` - Imágenes de proyectos

3. **Prueba localmente (opcional)**
   ```bash
   # Con Python 3
   python -m http.server 8000
   # Luego abre http://localhost:8000
   ```

4. **Sube cambios a tu servicio de hosting**
   - FTP
   - Gestor de archivos del hosting
   - Control panel de tu proveedor

## ⚙️ Configuración y Personalización

### 1️⃣ Información Personal

Edita [index.html](index.html) y busca estos elementos:

**Barra de navegación:**
```html
<div class="logo">Tu Nombre</div>
```

**Sección Hero (presentación principal):**
```html
<h1>Hola, soy Tu Nombre</h1>
<p>Tu descripción o frase personal</p>
```

**Datos de contacto (al final):**
```html
<p><a href="mailto:tu-email@ejemplo.com">tu-email@ejemplo.com</a></p>
<p><a href="https://github.com/tu-usuario">github.com/tu-usuario</a></p>
<p><a href="https://linkedin.com/in/tu-usuario">linkedin.com/in/tu-usuario</a></p>
```

### 2️⃣ Agregar/Editar Proyectos

**Agrega imágenes:**
1. Crea la carpeta `img` si no existe
2. Coloca tus capturas de pantalla con nombres: `proyecto1.png`, `proyecto2.png`, etc.

**Edita los datos en HTML:**
```html
<div class="project-card">
    <div class="project-image">
        <img src="img/proyecto1.png" alt="Nombre del Proyecto">
    </div>
    <div class="project-info">
        <h3>Bella Make Up</h3>
        <p>Descripción breve del proyecto</p>
        <div class="project-tech">
            <span>HTML</span>
            <span>CSS</span>
            <span>JavaScript</span>
        </div>
        <div class="project-links">
            <a href="https://link-del-proyecto.com" target="_blank" class="link">Ver Proyecto</a>
            <a href="https://github.com/tu-usuario/proyecto" target="_blank" class="link">GitHub</a>
        </div>
    </div>
</div>
```

### 3️⃣ Actualizar Habilidades

En la sección "Habilidades", modifica el porcentaje (width):
```html
<div class="skill-item">
    <span>HTML5</span>
    <div class="progress-bar">
        <div class="progress" style="width: 85%"></div>
    </div>
</div>
```

### 4️⃣ Cambiar Tema de Colores

En [styles.css](styles.css), edita las variables CSS:
```css
:root {
    --primary-color: #0d47a1;       /* Azul principal */
    --secondary-color: #1565c0;     /* Azul secundario */
    --dark-bg: #0a1929;             /* Fondo oscuro */
    --light-bg: #1a2332;            /* Fondo claro */
    --text-dark: #ffffff;           /* Texto principal */
    --text-light: #b0bec5;          /* Texto secundario */
}
```

### 5️⃣ Configurar Formulario de Contacto

El formulario está integrado con **Formspree** para recibir emails:

**Pasos:**
1. Ve a [formspree.io](https://formspree.io)
2. Crea una cuenta
3. Crea un nuevo formulario
4. Copia el endpoint (ID del formulario)
5. Edita [index.html](index.html) - línea del formulario:
   ```html
   <form class="contact-form" id="contactForm" method="POST" action="https://formspree.io/f/TU_ID_AQUI">
   ```

6. **Confirma tu email** en Formspree
7. ¡Listo! Recibirás emails cada vez que alguien use el formulario

**Recibirás:**
- Email con los datos del contacto
- Los datos también se guardan en tu panel de Formspree

## 🎨 Características Avanzadas

### Menú Responsivo
- En **desktop**: El menú permanece visible
- En **móvil**: Menú hamburguesa que se cierra al seleccionar

### Animaciones
- Hero section con fade-in
- Estadísticas con contadores animados
- Proyectos con efecto zoom al pasar el mouse
- Smooth scroll entre secciones

### Performance
- Cero dependencias externas
- CSS optimizado
- JavaScript minificable
- Imágenes responsive

## 📱 Responsive Design

El sitio se adapta a:
- **Desktop** (>768px): Navegación clásica horizontal
- **Tablet** (481px - 768px): Adaptación de grid
- **Móvil** (<480px): Menú hamburguesa completo

## 🐛 Solución de Problemas

### Las imágenes no aparecen
- Verifica que estén en la carpeta `img/`
- Revisa que los nombres coincidan: `proyecto1.png`, `proyecto2.png`
- Abre la consola (F12) para ver errores

### El formulario no funciona
- Confirma tu email en Formspree
- Verifica que el endpoint sea correcto en el HTML
- Prueba con datos válidos

### Los estilos se ven raros
- Limpia el caché del navegador (Ctrl+Shift+R)
- Verifica que `styles.css` esté en la misma carpeta que `index.html`

### Menú no aparece en móvil
- Abre la consola (F12 → Console)
- Busca errores de JavaScript
- Verifica que `script.js` esté vinculado correctamente

## 📦 Publicación en Servidor

**Tu portafolio ya está publicado y en vivo.**

### Actualizar Cambios en Producción

Si realizas ediciones locales y necesitas actualizar el sitio en línea:

**Opción 1: FTP (Recomendado)**
1. Conecta con tu cliente FTP (FileZilla, WinSCP, etc.)
2. Sube los archivos modificados:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `img/` (nuevas imágenes)
3. Reemplaza los existentes en el servidor

**Opción 2: Gestor de Archivos Web**
1. Accede al panel de control de tu hosting
2. Busca "File Manager" o "Gestor de Archivos"
3. Sube/reemplaza los archivos necesarios
4. Confirma los cambios

**Opción 3: SFTP/SSH (Avanzado)**
1. Conéctate vía SSH a tu servidor
2. Navega a la carpeta raíz del sitio
3. Usa `scp` o `sftp` para transferir archivos

### Consideraciones Importantes

- 🔄 Los cambios pueden tardar 5-30 minutos en ser visibles (cache del navegador)
- 🔒 Asegúrate de usar HTTPS en tu servidor
- 📧 Formspree debe ser accesible desde tu dominio
- 🖼️ Las imágenes deben estar en la carpeta `img/`
- ✅ Verifica que no hay errores en la consola (F12)

## 📚 Recursos Útiles

- [MDN - HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [MDN - CSS](https://developer.mozilla.org/es/docs/Web/CSS)
- [MDN - JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)
- [CSS-Tricks](https://css-tricks.com) - Tutoriales avanzados
- [Google Fonts](https://fonts.google.com) - Tipografías gratuitas
- [Unsplash](https://unsplash.com) - Imágenes gratis
- [Formspree](https://formspree.io) - Formularios sin servidor

## 🎯 Próximos Pasos

- [ ] Agregar más proyectos con capturas de pantalla
- [ ] Crear página dedicada para cada proyecto
- [ ] Agregar blog para compartir artículos
- [ ] Implementar dark/light mode toggle
- [ ] Agregar sección de testimonios
- [ ] Optimizar imágenes para mejor rendimiento
- [ ] Agregar lazy loading de imágenes
- [ ] Crear versión en inglés
- [ ] Agregar música de fondo (opcional)
- [ ] Estadísticas de visitantes

## 👨‍💻 Autor

**[Tu Nombre]** - Estudiante de Desarrollo de Software  
📧 Email: tu-email@ejemplo.com  
🔗 GitHub: [@tu-usuario](https://github.com/tu-usuario)  
🔗 LinkedIn: [tu-usuario](https://linkedin.com/in/tu-usuario)

## 📄 Licencia

Este proyecto es libre de usar y modificar. No requiere atribución, aunque es apreciada.

## 🙏 Agradecimientos

Gracias a todos los que visitan mi portafolio y me ayudan a mejorar.

---

🤝 **¿Preguntas o sugerencias?** Contacta por email o redes sociales

**Última actualización**: Marzo 2026
 🚀

