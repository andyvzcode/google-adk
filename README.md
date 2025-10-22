# 🚀 Aprendiendo Google ADK (Agent Development Kit)

## 📚 Descripción

Este repositorio documenta mi proceso de aprendizaje del **Google Agent Development Kit (ADK)**, un framework de código abierto diseñado por Google para desarrollar agentes de IA y sistemas multiagente inteligentes.

## 🎯 ¿Qué es Google ADK?

El **Agent Development Kit (ADK)** es un framework que simplifica la creación de agentes inteligentes capaces de:

- 🤖 Colaborar en sistemas multiagente
- 🔧 Usar herramientas (tools) como búsqueda, APIs, etc.
- 🧠 Integrar múltiples modelos de IA (Gemini, Claude, GPT, Llama)
- 🎼 Orquestar flujos de trabajo complejos
- 🚀 Prepararse para producción de manera profesional

## 📂 Estructura del Proyecto

```
adk/
├── 1er Agent/              # Mi primer agente con ADK
│   ├── __init__.py
│   └── agent.py           # Agente de clima y hora actual
├── clase 2/               # Manejo avanzado de LLMs
│   └── Manejo de LLM.ipynb
└── Introduccion a ADK.ipynb  # Tutorial completo de introducción
```

## 🔧 ¿Qué estoy aprendiendo?

### 1. **Fundamentos de ADK**
- Arquitectura de agentes
- Componentes principales: Agents, Tools, Runners, Sessions
- Instalación y configuración del entorno

### 2. **Creación de Agentes**
He creado agentes que pueden:
- 🔍 Buscar información en Google en tiempo real
- 🌤️ Consultar el clima de diferentes ciudades
- 🕐 Obtener la hora actual en múltiples zonas horarias
- 💬 Mantener conversaciones contextuales

### 3. **Integración de Herramientas (Tools)**
- Uso de herramientas preconstruidas (google_search)
- Creación de funciones personalizadas
- Integración con APIs externas (wttr.in para clima)

### 4. **Manejo Avanzado de LLMs**
- **LiteLLM**: Uso de múltiples modelos (Gemini, Claude, GPT)
- **Parámetros de control**: temperature, top_p, max_tokens
- **Outputs estructurados**: Pydantic para respuestas JSON validadas

### 5. **Interfaz y Despliegue**
Aprendiendo a usar las herramientas CLI de ADK:
```bash
adk web        # Interfaz web interactiva
adk run        # Ejecución por consola
```

## 🛠️ Tecnologías Utilizadas

- **Python 3.14**
- **Google ADK 1.4.2**
- **LiteLLM 1.73.0**
- **Pydantic 2.12.3**
- **Jupyter Notebooks** para experimentación

## 🎓 Conceptos Clave Aprendidos

### Agentes (Agents)
```python
Agent(
    name="mi_agente",
    model="gemini-2.5-flash",
    description="Descripción del agente",
    instruction="Instrucciones de comportamiento",
    tools=[funciones_disponibles]
)
```

### Runners
El componente que gestiona la ejecución y la interacción con el agente:
```python
runner = Runner(
    agent=mi_agente,
    app_name="mi_app",
    session_service=session_service
)
```

### Sesiones (Sessions)
Mantienen el contexto y el historial de la conversación para permitir interacciones continuas.

## 📝 Ejemplo de Agente Creado

Mi primer agente funcional combina dos herramientas:
1. **get_weather(city)**: Obtiene el clima actual de una ciudad
2. **get_current_time(city)**: Retorna la hora local de una ciudad

El agente entiende la intención del usuario y llama a la función apropiada automáticamente.

## 🌟 Próximos Pasos

- [ ] Crear agentes multiagente más complejos
- [ ] Implementar orquestación paralela y secuencial
- [ ] Desplegar un agente en producción
- [ ] Explorar evaluación y depuración avanzada
- [ ] Integrar con bases de datos vectoriales

## 📖 Recursos

- [Google ADK Documentation](https://github.com/google/agent-development-kit)
- [Google AI Studio](https://aistudio.google.com/)
- [LiteLLM Documentation](https://docs.litellm.ai/)

## 🔑 Configuración

Para ejecutar estos ejemplos necesitas:
```bash
pip install google-adk==1.4.2 litellm python-dotenv pydantic
```

Y configurar tu API Key de Google AI Studio como variable de entorno:
```bash
export GOOGLE_API_KEY="tu-api-key-aqui"
```

---

⭐ Este es un proyecto de aprendizaje activo y en constante evolución.
