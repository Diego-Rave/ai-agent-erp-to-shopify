# \# 🚀 AI-Agentic ETL: Sincronización ERP a Shopify

# 

# Este repositorio contiene un flujo de trabajo de \*\*n8n\*\* diseñado bajo principios de \*\*Clean Architecture\*\*. Funciona como un pipeline ETL (Extract, Transform, Load) que integra un ERP de origen con Shopify, utilizando inteligencia artificial para enriquecer los datos en tránsito de forma automática y determinista.

# 

# \## 🧠 Arquitectura y Stack Tecnológico

# \* \*\*Orquestador:\*\* n8n

# \* \*\*Origen (Extract):\*\* FastAPI (Python) simulando endpoints del ERP (BNET).

# \* \*\*Transformación Agéntica (Transform):\*\* Groq API (Llama 3.3 70B) para procesamiento de lenguaje natural ultrarrápido y generación estructurada de JSON.

# \* \*\*Destino (Load):\*\* Shopify GraphQL Admin API.

# 

# \## 🔄 Fases del Pipeline (ETL)

# 

# 1\. \*\*Extract (Extracción de Datos):\*\*

# &#x20;  \* Un Webhook o disparador manual inicia el flujo.

# &#x20;  \* Se realiza una petición HTTP GET a la API del ERP para obtener los productos activos (SKU, precios, stock).

# &#x20;  \* Un nodo iterador aísla los productos para procesarlos de a uno por vez, garantizando la integridad de los datos.

# 

# 2\. \*\*Transform (Enriquecimiento con IA):\*\*

# &#x20;  \* Implementación de un \*Rate Limiter\* manual (nodo Wait) para evitar bloqueos por cuotas de API.

# &#x20;  \* Un Agente de IA recibe el JSON plano del producto.

# &#x20;  \* \*\*Llama 3\*\* asume el rol de Copywriter SEO: transforma descripciones básicas en HTML comercial persuasivo, genera prompts para imágenes en inglés y establece políticas de inventario estrictas (`DENY`).

# &#x20;  \* Un bloque de JavaScript valida y empaqueta el objeto resultante.

# 

# 3\. \*\*Load (Carga en destino):\*\*

# &#x20;  \* El payload transformado se inyecta directamente en las variables de una mutación `productSet` de GraphQL.

# &#x20;  \* Se envía a la tienda de Shopify mediante autenticación segura por cabeceras (`X-Shopify-Access-Token`).

# 

# \## 🛠️ Cómo usar este flujo en tu entorno

# 

# 1\. Clona este repositorio o descarga el archivo `orquestador\_bnet\_shopify.json`.

# 2\. Abre tu instancia local o cloud de \[n8n](https://n8n.io/).

# 3\. Ve a \*\*Workflows\*\* > \*\*Import from File...\*\* y selecciona el archivo JSON.

# 4\. \*\*Configura tus credenciales:\*\*

# &#x20;  \* \*\*Groq API:\*\* Crea una credencial en el nodo de Llama 3 con tu API Key gratuita de \[Groq Console](https://console.groq.com/).

# &#x20;  \* \*\*Shopify:\*\* Edita la credencial del último nodo HTTP Request. Usa el nombre `X-Shopify-Access-Token` y pega el token de acceso de tu aplicación personalizada (`shpat\_...`).

# &#x20;  \* \*\*ERP:\*\* Asegúrate de actualizar la URL del primer nodo HTTP Request para que apunte a tu servidor FastAPI (ej. usando ngrok).

# 

# 

