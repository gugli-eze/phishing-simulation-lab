# Simulación de Ataque Phishing y Captura de Credenciales con GoPhish y MailHog

## 🛡️ Resumen Ejecutivo
Este laboratorio demuestra la ejecución controlada de una simulación de ingeniería social (Phishing) en un entorno de red local aislado. El objetivo es analizar el vector de ataque mediante la duplicación de una página de autenticación legítima, el envío de correos maliciosos a través de un servidor SMTP ficticio y la posterior interceptación de credenciales en texto plano para concientización y evaluación de riesgos de seguridad.

---

## 🛠️ Arquitectura y Herramientas
* **Atacante / Navegador de Análisis:** Kali Linux
* **Servidor Backend (Servicios):** Ubuntu Server (`10.0.2.11`)
* **Framework de Phishing:** GoPhish v0.12+ (Puertos `80` HTTP y `3333` HTTPS)
* **Servidor SMTP / Captura de Correo:** MailHog (Puertos `1025` SMTP y `8025` Web UI)

---

## 📋 Desarrollo del Laboratorio (Paso a Paso)

### Fase 1: Configuración del Entorno y Plantillas
1. **Verificación de Servicios Activos:** Se ejecutaron e iniciaron los servicios de GoPhish y MailHog en el servidor Ubuntu, asegurando el binding en las interfaces locales para la captura de tráfico.
   
   ![Servicios Activos](img/01_servicios_activos_gophish_mailhog.jpg)

2. **Diseño de Landing Page:** Se importó el código HTML/CSS para clonar la interfaz del portal de inicio de sesión objetivo. Se configuró la captura de datos del formulario y contraseñas (`Capture Submitted Data` y `Capture Passwords`), asignando una redirección posterior a un sitio seguro.

   ![Configuración Landing Page](img/02_configuracion_landing_page.jpg)

---

### Fase 2: Configuración y Lanzamiento de la Campaña
3. **Creación de la Campaña en GoPhish:** Se definió una nueva campaña integrando la plantilla de correo de ingeniería social, el grupo objetivo y asignando la IP del servidor de phishing (`http://10.0.2.11`).

   ![Creación de Campaña](img/03_creacion_nueva_campana.jpg)

4. **Recepción del Correo Malicioso:** La víctima objetivo recibe el correo electrónico simulado dentro de la bandeja de entrada de MailHog, el cual contiene un mensaje persuasivo y un enlace con un identificador único (`?rid=...`).

   ![Correo Recibido en MailHog](img/04_mailhog_correo_phishing_recibido.jpg)

---

### Fase 3: Explotación y Captura de Datos
5. **Despliegue del Login Falso:** Al hacer clic en el enlace del correo, la víctima es redirigida a la página clonada que simula la plataforma oficial.

   ![Landing Page Desplegada](img/05_landing_page_login_falso_desplegado.jpg)

6. **Ingreso de Credenciales:** La víctima introduce sus datos de acceso (usuario y contraseña) dentro de los campos de texto del formulario engañoso.

   ![Ingreso de Credenciales](img/06_formulario_login_credenciales_ingresadas.jpg)

7. **Redirección de la Víctima:** Tras presionar el botón de envío, el servidor procesa la solicitud POST y redirige automáticamente al usuario al dominio legítimo para evitar sospechas.

   ![Redirección Post-Login](img/07_redireccion_exitosa_post_login.jpg)

---

### Fase 4: Análisis de Métricas y Registro de Evidencias
8. **Métricas Generales en Dashboard:** GoPhish registra en tiempo real todo el flujo del ataque: envío, apertura del correo, clic en el enlace y la posterior entrega de datos.

   ![Dashboard de Métricas](img/08_gophish_dashboard_metricas_campana.jpg)

9. **Registro de Credenciales Capturadas:** En el desglose de resultados de la campaña, se valida la captura exitosa del nombre de usuario y la contraseña en texto plano en la base de datos del servidor.

   ![Credenciales Capturadas](img/09_gophish_registro_credenciales_capturadas.jpg)

---

## 🔒 Medidas de Mitigación y Recomendaciones
1. **Implementación de 2FA/MFA:** El uso de autenticación de múltiples factores basada en FIDO2/WebAuthn previene el acceso no autorizado incluso si la contraseña ha sido comprometida.
2. **Capacitación en Concientización:** Entrenar al personal para identificar indicadores clave de phishing (revisión estricta de dominios, encabezados HTTP y solicitudes urgentes de datos).
3. **Filtros de Correo y Autenticación de Dominio:** Configuración estricta de registros **SPF**, **DKIM** y **DMARC** para evitar la suplantación de identidad por correo electrónico.
