
# 🚀 Práctica Formativa Obligatoria 2: Prompt Engineering en Agentes de IA

> **Instituto de Formación Técnica Superior (IFTS) N.° 29**

## 📋 Información del Proyecto

-   **👨‍💻 Estudiante:** Rodrigo Pinto
    
-   **📚 Asignatura:** Desarrollo de Sistemas Web (Front End)
    
-   **📅 Fecha de Entrega:** 26 de Junio de 2026
    
-   **🌐 Despliegue Oficial:** **[🚀 Ver Proyecto en Vivo (Vercel)](https://front-tpo-2.vercel.app/)**
    

## 🎯 Objetivo de la Práctica

El propósito de esta entrega es diseñar y estructurar un **único prompt inicial de alta precisión**, basado en los lineamientos de las guías oficiales de OpenAI y Anthropic.

Este prompt fue ejecutado en dos agentes de desarrollo de software de manera autónoma —**sin ninguna edición manual de código**— para priorizar el análisis sobre el diseño de la instrucción. El experimento busca evaluar y comparar en ambos modelos:

-   ⚙️ Capacidad de resolución autónoma y completitud visual.
    
-   🎨 Calidad de diseño UI/UX y adaptabilidad responsive (Mobile First).
    
-   🔌 Lógica de consumo de una API externa de cotizaciones financieras.
    

**🏢 Temática Elegida:** El desarrollo de una Landing Page para **Dynamis**, una plataforma SaaS B2B de e-commerce e infraestructura transaccional.

## 🤖 Agentes de Desarrollo Enfrentados

Para este proyecto se seleccionaron dos herramientas de última generación para contrastar sus metodologías de trabajo y resultados visuales:

**Característica**

**🔵 Agente 1**

**🟢 Agente 2**

**Herramienta**

**Cursor**

**Codex (OpenAI)**

**Modelo de Lenguaje**

Composer 2.5 Fast

GPT-5.5 (Razonamiento Medium)

**Entorno de Trabajo**

Modo Composer / Generación autónoma en directorio local

Interfaz de Chat / Agente conversacional

## 📝 El Prompt de Alta Precisión

A continuación se detalla la instrucción exacta y definitiva, la cual fue provista de forma idéntica a ambos agentes:

> **Actúa como un desarrollador Front-End Senior y Diseñador UI/UX experto.** Tu tarea es generar el código completo, funcional y de producción para un proyecto web de dos archivos (`index.html` y `landing.html`). El proyecto es para "Dynamis", una plataforma SaaS B2B de e-commerce e infraestructura transaccional.
> 
> **Contexto y Stack Técnico Estricto:**
> 
> -   Utiliza exclusivamente HTML5, JavaScript puro (Vanilla JS) y Tailwind CSS importado vía CDN (`<script src="[https://cdn.tailwindcss.com](https://cdn.tailwindcss.com)"></script>`).
>     
> -   **REGLA DE ORO:** Escribe el código 100% completo para ambos archivos en tu respuesta. No dejes comentarios del tipo "inserta tu código aquí", no recortes estilos ni omitas la lógica. El código debe funcionar con solo abrir los archivos en el navegador.
>     
> 
> **Archivo 1: `index.html` (Portada de Acceso de Alto Impacto)**
> 
> Esta es la carta de presentación. El diseño debe ser visualmente deslumbrante, moderno y tecnológico.
> 
> -   **Estilo visual:** Utiliza un fondo oscuro con gradientes sutiles (ej. un fondo `slate-900` con destellos púrpura y azul). Aplica un efecto "Glassmorphism" (fondo semitransparente con desenfoque/blur) para el contenedor principal.
>     
> -   **Contenido:** Un título principal llamativo (ej. "Laboratorio de Agentes IA - Dynamis") y **tres tarjetas amplias** (no simples botones) dispuestas en grilla o columna.
>     
> -   **Interacción:** Las tarjetas deben tener animaciones suaves al pasar el mouse (escala, cambio de brillo o sombra).
>     
> -   **Enlaces exactos requeridos:**
>     
>     1.  Tarjeta 1: "Ver texto plano del prompt utilizado" (Apunta a `prompt.txt`).
>         
>     2.  Tarjeta 2: "Landing Page - Primer Agente" (Apunta a `landing.html`. Incluye una insignia indicando tu nombre como modelo de IA).
>         
>     3.  Tarjeta 3: "Landing Page - Segundo Agente" (Apunta a `#`, con estilo visual apagado/deshabilitado y un texto que diga "Próximamente").
>         
> 
> **Archivo 2: `landing.html` (Landing Page SaaS de Dynamis)**
> 
> Debe ser totalmente responsiva (Mobile First) y mantener la misma paleta de colores corporativa y tecnológica. Incluye en orden:
> 
> 1.  **Cabecera:** Menú de navegación fijo con un botón para "Volver a la Portada" (`index.html`).
>     
> 2.  **Hero Section:** Título principal orientado a PyMEs ("Escala tu e-commerce sin límites"), subtítulo explicativo y botón CTA.
>     
> 3.  **Sobre Nosotros:** Descripción de Dynamis como motor transaccional.
>     
> 4. **Servicios (Widget Financiero API)**: Destaca los servicios. **Obligatorio**: Integra un bloque de Vanilla JS (fetch) al final del <body> que consuma la API pública ([https://open.er-api.com/v6/latest/USD](https://open.er-api.com/v6/latest/USD)). Dibuja un widget de "Cotizaciones en Tiempo Real" estilizado con Tailwind que extraiga y muestre los valores de EUR, GBP y JPY desde el objeto rates de la respuesta JSON. Maneja estados de loading, usa try/catch y provee un renderizado de error amigable ("Cotizaciones no disponibles temporalmente") si la API falla.
>     
> 5.  **Testimonios:** Tres tarjetas modernas de clientes.
>     
> 6.  **Contacto:** Formulario maquetado con validaciones nativas de HTML5 (visual, sin backend).
>     
> 7.  **Footer:** Pie de página oscuro con redes sociales.
>     
> 
> Por favor, entrégame primero el bloque de código completo para `index.html` y luego el bloque completo para `landing.html`.