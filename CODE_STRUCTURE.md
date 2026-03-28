# 📚 Estructura del Código

Documentación técnica de la estructura y arquitectura del proyecto.

## 📁 Estructura de Directorios

```
portafolio/
├── index.html          # Archivo principal HTML
├── styles.css          # Estilos CSS
├── script.js           # JavaScript
├── img/                # Imágenes de proyectos
│   ├── proyecto1.png
│   ├── proyecto2.png
│   └── proyecto3.png
├── README.md           # Documentación principal
├── QUICKSTART.md       # Guía rápida
├── CHANGELOG.md        # Historial de versiones
├── CODE_STRUCTURE.md   # Este archivo
├── CONTRIBUTING.md     # Guía de contribución
├── LICENSE             # Licencia MIT
├── .gitignore          # Configuración Git
└── package.json        # Metadatos del proyecto
```

## 🏗️ Arquitectura HTML

### Estructura Base

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <!-- Meta tags, CSS, configuración -->
</head>
<body>
    <!-- Navbar fijo en el top -->
    <nav class="navbar">
    
    <!-- Secciones principales -->
    <section id="home" class="hero">
    <section id="about" class="about">
    <section id="projects" class="projects">
    <section id="skills" class="skills">
    <section id="contact" class="contact">
    
    <!-- Footer -->
    <footer class="footer">
    
    <!-- Scripts -->
    <script src="script.js"></script>
</body>
</html>
```

## 🎨 Organización CSS

### Variables Globales
```css
:root {
    --primary-color: #0d47a1;
    --secondary-color: #1565c0;
    --dark-bg: #0a1929;
    --light-bg: #1a2332;
    --text-dark: #ffffff;
    --text-light: #b0bec5;
}
```

### Secciones CSS

1. **Reset y Variables** (líneas 1-30)
   - Variables de color
   - Reset de estilos
   - Configuración global

2. **Navegación** (líneas 35-95)
   - Navbar fijo
   - Links de navegación
   - Hamburger menu

3. **Hero Section** (líneas 100-160)
   - Banner principal
   - Animaciones fade-in
   - Gradiente de fondo

4. **Componentes** (líneas 165-...)
   - Botones
   - Cards
   - Formularios
   - Barras de progreso

5. **Responsive** (última sección)
   - Media queries
   - Adaptaciones de layout

## 🔧 JavaScript Modular

### Módulos Principales

#### 1. Mobile Menu Toggle
```javascript
// Maneja la apertura/cierre del menú en móvil
hamburger.addEventListener('click', () => {
    navLinks.style.display = 'flex' ? 'none' : 'flex';
});
```

#### 2. Smooth Scroll
```javascript
// Navegación suave entre secciones
a[href^="#"].addEventListener('click', (e) => {
    target.scrollIntoView({ behavior: 'smooth' });
});
```

#### 3. Intersection Observer
```javascript
// Anima elementos cuando son visibles
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
        }
    });
});
```

#### 4. Validación del Formulario
```javascript
// Valida campos y envía a Formspree
contactForm.addEventListener('submit', (e) => {
    // Validaciones
    // Envío
});
```

## 📊 Componentes Reutilizables

### Card de Proyecto
```html
<div class="project-card">
    <div class="project-image">
        <img src="img/proyecto.png" alt="">
    </div>
    <div class="project-info">
        <h3>Título</h3>
        <p>Descripción</p>
        <div class="project-tech">
            <span>Tecnología</span>
        </div>
    </div>
</div>
```

### Skill Item
```html
<div class="skill-item">
    <span>Nombre</span>
    <div class="progress-bar">
        <div class="progress" style="width: 85%"></div>
    </div>
</div>
```

### Formulario Contact
```html
<form method="POST" action="https://formspree.io/f/...">
    <div class="form-group">
        <label for="name">Nombre</label>
        <input type="text" id="name" name="name">
    </div>
</form>
```

## 🎯 Patrones de Diseño

### BEM Naming Convention
```css
/* Block */
.project-card { }

/* Element */
.project-card__image { }
.project-card__info { }

/* Modifier */
.project-card--featured { }
```

### CSS Variables para Temas
```css
:root {
    --primary-color: #0d47a1;
    --secondary-color: #1565c0;
}

.btn-primary {
    background: var(--primary-color);
    color: var(--text-dark);
}
```

### Mobile-First Responsive
```css
/* Base: Mobile */
.container { grid-template-columns: 1fr; }

/* Tablet */
@media (min-width: 768px) {
    .container { grid-template-columns: 1fr 1fr; }
}

/* Desktop */
@media (min-width: 1024px) {
    .container { grid-template-columns: repeat(3, 1fr); }
}
```

## 📈 Performance

### Optimizaciones Implementadas

1. **CSS**
   - Variables reutilizables
   - Transitions suaves
   - Media queries optimizadas

2. **JavaScript**
   - Vanilla JS (sin librerías)
   - Event delegation
   - Intersection Observer para lazy animations
   - Debouncing en scroll events

3. **Images**
   - `object-fit: cover` para mantener proporción
   - Responsive images con srcset (opcional)
   - Lazy loading (implementable)

4. **Rendering**
   - CSS transforms y opacity para animaciones (GPU accelerated)
   - Will-change en anime elementos
   - Minimal reflows/repaints

## 🔐 Seguridad

### Prácticas Seguidas

1. **Validación de Formulario**
   - Cliente side validation
   - Regex para emails
   - Campos requeridos

2. **Sanitización**
   - Formspree maneja la sanitización
   - No se ejecutan scripts en inputs

3. **HTTPS**
   - Recomendado para producción
   - Formspree fuerza HTTPS

## 🚀 Deployment

### Pre-deployment Checklist

- [ ] Todos los links actualizados
- [ ] Imágenes optimizadas
- [ ] Console sin errores
- [ ] Formulario funcional
- [ ] Email de Formspree confirmado
- [ ] Metadata correcta en HTML
- [ ] Open Graph tags (opcional)

### Archivos para Publicar

Los siguientes archivos son necesarios:
```
- index.html ✅
- styles.css ✅
- script.js ✅
- img/ ✅
- package.json ✅
- README.md ✅
- .gitignore ✅
- LICENSE ✅
```

Opcionales pero recomendados:
```
- CHANGELOG.md
- CONTRIBUTING.md
- QUICKSTART.md
- CODE_STRUCTURE.md
```

## 🠞 Rutas de Navegación

```
/                           → Home (Hero)
/#about                    → Sección About
/#projects                 → Sección Proyectos
/#skills                   → Sección Habilidades
/#contact                  → Sección Contacto

Contact Form POST → https://formspree.io/f/xykbkrgg
```

## 📱 Breakpoints Responsables

```css
/* Mobile */
max-width: 480px

/* Tablet */
min-width: 481px, max-width: 768px

/* Desktop */
min-width: 769px
```

## 🎨 Teoría de Colores

Esquema de colores azul oscuro profesional:

```
Azul Primario: #0d47a1    (Principal, CTAs)
Azul Secundario: #1565c0  (Hover, Acentos)
Fondo Oscuro: #0a1929     (Principal background)
Fondo Claro: #1a2332      (Cards, surfaces)
Texto Blanco: #ffffff     (Principal text)
Texto Gris: #b0bec5       (Secundario text)
Exitoso: #10b981          (Confirmaciones)
Error: #ef4444            (Errores)
```

---

**Última actualización**: Marzo 2026  
**Versión**: 1.0.0
