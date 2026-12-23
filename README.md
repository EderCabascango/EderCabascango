<h1 align="center">Hola, soy Wladimir Cabascango 👋</h1>
<h3 align="center">Data Scientist & MLOps Engineer · Founder de <a href="https://wladimircabascango.vercel.app/">Fuyu</a></h3>

<p align="center">
  <a href="https://www.linkedin.com/in/wladimir-cabascango-data"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://wladimircabascango.vercel.app/"><img src="https://img.shields.io/badge/Portafolio-111827?style=for-the-badge&logo=vercel&logoColor=white"/></a>
  <a href="mailto:wladimireder@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

---

### Sobre mí

Ingeniero en Telecomunicaciones convertido en científico de datos. Construyo soluciones de IA que resuelven problemas concretos de negocio: modelos de machine learning, pipelines en la nube y agentes con LLMs.

- 🚀 Fundador de **Fuyu**: soluciones de datos e IA para proveedores de internet y florícolas en Ecuador.
- 📡 Experiencia en **telecomunicaciones** y **retail**: predicción de churn y morosidad.
- 🤖 Hoy trabajo en **agentes de IA**, **RAG** y **LLMOps** (monitoreo y fallas de LLMs en producción).
- 📍 Quito, Ecuador · Español nativo · Inglés B1–B2

### Stack

**Cloud & MLOps**
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)

**IA & ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

**Datos & BI**
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

### Productos en Fuyu 🔒

> Repositorios privados: son productos comerciales de Fuyu. Puedo mostrar demos y arquitectura en una entrevista o reunión.

**🧠 FAS · Fuyu Agent System**: plataforma multi-cliente de agentes de IA para empresas.
Habilita, desde un panel de administración, agentes listos por cliente (ventas, soporte, cobranza y asistente interno) que se conectan a cualquier ERP mediante un contrato de API estándar y un conector **MCP** propio. Incluye guardrails de seguridad, permisos por rol (least privilege), aprobación humana en decisiones sensibles, trazabilidad de los datos detrás de cada decisión y métricas de observabilidad por agente. Es agnóstica de nube y de proveedor de modelos.
`LangGraph` `MCP` `RAG` `Text-to-SQL` `LLMOps` `Python`

**🌹 Fuyu Cortex**: ERP para el sector florícola con agentes integrados.
Cubre el flujo completo pedido → confirmación → despacho → factura. Los pedidos llegan por WhatsApp, correo o Teams a un agente de ventas conversacional que consulta disponibilidad por variedad y largo, aplica las políticas comerciales (RAG) y solo crea el pedido cuando el cliente confirma; los descuentos pasan a aprobación del gerente. Incluye un asistente de gestión interna que responde en lenguaje natural sobre los datos del ERP.
`LLM Agents` `RAG` `Text-to-SQL` `Cloudflare Workers` `SQL`

**📡 Fuyu Core AI**: capa de IA para proveedores de internet (ISP).
Agentes sobre WhatsApp para soporte técnico de nivel 1 con escalamiento a técnicos, validación de comprobantes de pago contra fraude (texto, imágenes y notas de voz), cobranza y ventas de planes, más un asistente interno para administradores y cobradores sobre los datos del ERP.
`Multimodal LLMs` `WhatsApp API` `RAG` `MCP` `Python`

**📉 Predicción de churn y morosidad para ISP**: modelo de ML de punta a punta.
Pipeline desde la ingesta de datos de clientes hasta la predicción de abandono y riesgo de mora, sobre una arquitectura de datos adaptable a distintos ISP, para priorizar acciones de retención y cobro. Es la base de mi trabajo de titulación.
`scikit-learn` `Feature Engineering` `MLOps` `SQL`

**💬 Agente de ventas Fuyu**: agente conversacional en WhatsApp.
Atiende prospectos, responde preguntas sobre los servicios, agenda citas virtuales en un calendario propio y pasa la conversación a un humano cuando el cliente lo pide.
`LangChain` `LangGraph` `WhatsApp`

### Proyectos open source

| Proyecto | Qué resuelve | Tecnología |
|---|---|---|
| [**fuyu-enterprise-rag**](https://github.com/EderCabascango/fuyu-enterprise-rag) | Búsqueda empresarial con IA sobre documentos internos, con búsqueda híbrida y observabilidad | Azure AI Search · GPT-4o · Bicep |
| [**RoseFlow-AI**](https://github.com/EderCabascango/RoseFlow-AI) | Plataforma de IA para el sector florícola: visión artificial, ingesta de documentos y optimización de rutas | Visión · LLMs · OR-Tools |
| [**Serverless ML Pipeline (GCP)**](https://github.com/EderCabascango/Production-Grade-Serverless-ML-Pipeline-with-Least-Privilege-IAM-on-GCP) | Pipeline de ML de punta a punta, listo para producción y con permisos mínimos | Vertex AI · BigQuery · Cloud Run |
| [**Churning-Clientes**](https://github.com/EderCabascango/Churning-Clientes) | Predicción de deserción de clientes | Regresión logística · Random Forest |

### Estadísticas

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=EderCabascango&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=EderCabascango&layout=compact&theme=github_dark&hide_border=true"/>
</p>

---

<p align="center"><i>¿Tienes un problema de datos que quieres resolver? Escríbeme.</i></p>
