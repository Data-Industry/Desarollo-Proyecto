# Guía Financiera Paso a Paso y Modelo de Facturación en Escalamiento a WhatsApp — GlucoGuía

**Proyecto:** GlucoGuía — Comparador de Insulina para Jubilados (Santa Cruz de la Sierra)  
**Fuente numérica oficial:** `extras/HERRAMIENTA_FINANCIERA_INSULINA_SANTA_CRUZ_2026.xlsx`  
**Tipo de cambio referencial:** Tipo de cambio oficial del Banco Central de Bolivia (BCB) — **Bs 11,90 / USD** (corte de modelado financiero; actualizado diariamente vía pipeline BCB).  
**Marco tributario aplicado:** Ley 843 de Bolivia — IVA 13 % incluido en el precio facturado e Impuesto a las Transacciones (IT) 3 %.

---

## 1. Resumen Ejecutivo: Dos Fases Operativas Claras

Para defender la parte financiera con total claridad ante el jurado, siempre se debe distinguir las **dos fases reales del proyecto**:

| Fase | Canal Operativo | Costo Operativo Mensual | Quién Paga |
| :--- | :--- | :---: | :--- |
| **Fase 0 — Hoy (Prototipo / MVP en Vivo)** | Web estática pública en GitHub Pages (`GlucoGuía`) — demuestra que el motor de datos, la IA y el chatbot ya existen y funcionan | **Bs 0 / mes** | Proyecto académico sin fines de lucro |
| **Fase 1 — Escalamiento Comercial (Año 1)** | **Chatbot oficial en WhatsApp Business API (Meta)** como canal principal + Servidor 24/7 (con web de respaldo) | **Bs 726 / mes** (fijos) + **Bs 48 / anunciante** (variables) | **Aliados del sector salud** (**Bs 450 / mes** con factura). El jubilado sigue pagando **Bs 0**. |

> **Punto clave para el jurado:** La web actual es nuestro **prototipo funcional a costo cero**. El modelo financiero de **Bs 6.603 de inversión** y **3 anunciantes de punto de equilibrio** está diseñado específicamente para operar y facturar en la **fase comercial de WhatsApp (API oficial de Meta)** — ya incluye desde el Mes 0 y el Mes 1 el servidor 24/7 y la API de Meta.

---

## 2. Desarrollo Financiero Paso a Paso (Cifra por Cifra)

### Paso 1: Inversión Inicial Total (Mes 0) — **Bs 6.603**

La inversión inicial se divide en dos componentes exactos según la metodología financiera:

#### A. Bienes de Inversión y Gastos de Puesta en Marcha (pago único antes de abrir)

| N.º | Concepto | Tipo | Monto (Bs) | Referencia |
| :---: | :--- | :--- | :---: | :--- |
| 1 | Dominio propio (`.com` / `.bo`) y certificado SSL anual | Activo intangible | **357** | USD 30 × Bs 11,90 |
| 2 | Configuración servidor cloud, webhook y verificación Meta Business | Puesta en marcha | **1.190** | USD 100 × Bs 11,90 |
| 3 | Revisión legal básica (privacidad, términos y marco Ley 1737) | Puesta en marcha | **700** | Asesoría legal inicial |
| | **Subtotal Bienes y Puesta en Marcha** | | **2.247** | |

#### B. Capital de Trabajo (colchón para operar 6 meses sin quedarse sin liquidez)

Primero definimos los **Costos Fijos Mensuales** para operar Web + WhatsApp 24/7:

| Concepto de Costo Fijo Mensual | Monto Mensual (Bs) | Referencia |
| :--- | :---: | :--- |
| Infraestructura cloud (VPS / PaaS + PostgreSQL 24/7) | **238** | USD 20/mes × Bs 11,90 |
| Acceso API oficial Meta WhatsApp Business + automatización | **238** | USD 20/mes × Bs 11,90 *(consultas de usuario en ventana de 24 h son gratis en Meta)* |
| Mantenimiento técnico y monitoreo de scrapers | **250** | Soporte operativo liviano del pipeline |
| **Total Costos Fijos Mensuales** | **726** | |

* **Capital de trabajo (6 meses cubiertos):** `Bs 726 × 6 =` **Bs 4.356**
* **Inversión Inicial Total (Mes 0):** `Bs 2.247 + Bs 4.356 =` **Bs 6.603**

---

### Paso 2: Costo Variable, Precio de Venta y Margen por Anunciante

Cada "unidad vendida" es **1 paquete mensual de visibilidad ética omnicanal (Web + WhatsApp)** facturado a un aliado del sector salud.

#### A. Costo Variable por Unidad (sube solo si tenemos un cliente activo más)

| Concepto de Costo Variable | Monto por Cliente / Mes (Bs) | Justificación |
| :--- | :---: | :--- |
| Plantillas proactivas API Meta WhatsApp (asignación por anunciante) | **24** | Uso incremental de plantillas de utilidad Meta (~USD 2) |
| Soporte comercial y reporte mensual de visibilidad | **18** | Reporte simple de impresiones y derivaciones |
| Comisión de cobro y facturación electrónica (QR / transferencia) | **6** | Costo transaccional y emisión de factura |
| **Total Costo Variable Unitario** | **48** | |

#### B. Precio de Venta e Impuestos (Ley 843)

* **Referencias de mercado:** Competencia local promedio `Bs 550/mes` · Disposición a pagar estimada `Bs 480/mes`.
* **Precio de venta con factura:** **Bs 450,00 / mes**
* **IVA incluido (13 %):** `Bs 450 × 0,13 = Bs 58,50` *(pertenece a Impuestos Nacionales)*
* **Precio neto sin IVA (ingreso real):** `Bs 450 × 0,87 =` **Bs 391,50**
* **Impuesto a las Transacciones (IT 3 %):** `Bs 391,50 × 0,03 =` **Bs 11,75**
* **Margen de Contribución por anunciante:**
  $$\text{Margen} = 391,50 - 11,75 - 48,00 = \mathbf{Bs\ 331,75}\ \text{(84,7 \% sobre venta neta)}$$

---

### Paso 3: Punto de Equilibrio (PE)

$$\text{Punto de Equilibrio} = \frac{\text{Costos Fijos Mensuales}}{\text{Margen de Contribución Unitario}} = \frac{726}{331,75} = 2,19 \approx \mathbf{3\ anunciantes\ al\ mes}$$

* Con **3 anunciantes activos** (`3 × Bs 391,50 = Bs 1.174,50` netos de ventas mensuales), cubrimos el 100 % de los costos fijos (`Bs 726`), los costos variables (`Bs 144`), el IT (`Bs 35,24`) e incluso el presupuesto mensual de marketing (`Bs 200`), logrando flujo operativo positivo desde el **Mes 4**.

---

### Paso 4: Proyección de Ventas y Flujo de Caja del Año 1

| Indicador del Año 1 | Resultado | Interpretación para la Defensa |
| :--- | :---: | :--- |
| **Crecimiento de clientes (Mes 1 → Mes 12)** | `1, 2, 2, 3, 4, 4, 5, 5, 5, 6, 6, 6` anunciantes | Adopción conservadora y realista en Santa Cruz |
| **Marketing y ventas mensual** | `Bs 150` (Meses 1–3) → `Bs 200` (Meses 4–12) | Enfoque comercial directo B2B con farmacias y distribuidores |
| **Mes de Punto de Equilibrio** | **Mes 4** (3 anunciantes activos) | A partir del Mes 4 la operación se autofinancia |
| **Saldo de caja más bajo del año** | **+Bs 3.387** (en el Mes 3) | **Nunca hay déficit ni caja negativa** gracias al capital de trabajo |
| **Saldo de caja al cierre del Año 1** | **+Bs 9.650** | Excedente suficiente para financiar expansión a Cochabamba y La Paz |

---

## 3. Pregunta Clave de Defensa: ¿Cómo Facturamos y Ganamos Dinero al Escalar a WhatsApp (API de Meta)?

> **Pregunta literal del jurado en la práctica:**  
> *"Si la página web es solo el prototipo y la inversión de Bs 6.603 es para escalar al chatbot oficial en WhatsApp con la API de Meta, ¿cómo facturan y cómo ganan dinero en WhatsApp? ¿Quién pagaría y por qué?"*

### 3.1. Quién paga y por qué le conviene pagar **Bs 450/mes**

El cliente pagador **nunca es el jubilado** (acceso 100 % gratis siempre). Quienes pagan son **aliados del sector salud en Santa Cruz** porque les ofrecemos algo que Facebook o Instagram no pueden darles: **una audiencia 100 % segmentada de pacientes diabéticos insulinodependientes y sus cuidadores** que compran insumos todos los meses (cero desperdicio publicitario).

| Tipo de Aliado Pagador | Qué vende (no es insulina bajo receta) | Por qué le conviene pagar Bs 450/mes |
| :--- | :--- | :--- |
| **Distribuidores de insumos de diabetes** | Tiras reactivas, glucómetros, lancetas, agujas para pluma, jeringas U-100, bolsas térmicas y geles refrigerantes | Una caja de tiras cuesta entre `Bs 150` y `Bs 300`; con solo **3 clientes nuevos al mes** que lleguen desde GlucoGuía ya recuperan la inversión. |
| **Laboratorios clínicos y clínicas** | Análisis trimestrales de Hemoglobina Glicosilada (`HbA1c`), glucosa, podología (pie diabético), nutrición y oftalmología | Son servicios recurrentes cada 3 meses; en redes sociales tradicionales queman presupuesto llegando a gente sin diabetes. |
| **Farmacias independientes (de barrio o cadenas medianas)** | Hoy en el MVP solo mostramos **Farmacorp, Chávez y Telchi** porque son las 3 cadenas grandes con catálogo web público. Existen cientos de farmacias independientes sin e-commerce que pierden clientes frente a las grandes. | Pueden aparecer como **Aliado Salud en su zona/anillo** (por ejemplo, ofreciendo delivery con cadena de frío o consulta directa por WhatsApp), siempre **separado del ranking de precios** y sin alterar jamás quién sale más barato. |

---

### 3.2. Cómo funciona y cómo se ve el espacio publicitario dentro de WhatsApp

En WhatsApp **jamás enviamos spam ni mensajes masivos no solicitados** (Meta bloquea eso y espanta al adulto mayor). El espacio publicitario funciona **únicamente dentro de la respuesta que el propio usuario pidió** (aprovechando la ventana de servicio gratuita de 24 horas de Meta API):

#### Ejemplo exacto de cómo se ve en el chat de WhatsApp:

> **Jubilado (audio o texto):**  
> *«Hola, ¿dónde está más barata la Lantus hoy?»*
>
> **GlucoGuía:**  
> **Lantus (Vial 10 ml • Glargina)**  
> 🟢 Disponibilidad observada  
> • **Farmacias Chávez:** Bs 639,00 *(Mejor precio — Ahorras Bs 37,76)*  
> • **Farmacorp:** Bs 676,76  
> *Consejo: Confirma stock antes de salir.*
>
> ────────────────────  
> **Espacio Aliado Salud** *(publicidad independiente)*  
> ¿Necesitas tiras reactivas, agujas U-100 o bolsa térmica? **Distribuidora MedSalud SCZ** ofrece **10 % de descuento para jubilados** con envío a domicilio.  
> 👉 *Toca aquí para escribirles por WhatsApp*

#### Por qué este formato funciona y supera cualquier objeción:
1. **No molesta ni engaña al usuario:** El jubilado recibe primero exactamente lo que preguntó, 100 % neutral.
2. **Costo Bs 0 en Meta API:** Como la conversación la inicia el usuario, responder dentro de las 24 horas es gratuito en Meta.
3. **Cumple la Ley 1737 (Ley del Medicamento de Bolivia):** No promociona medicamentos bajo receta médica, sino insumos de apoyo (tiras, lancetas, glucómetros, bolsas térmicas), análisis clínicos o servicios de entrega refrigerada.
4. **Conversión directa (*Click-to-WhatsApp*) y medible:** A diferencia de un banner web pasivo, el paciente está a un toque de escribirle al aliado. Cada mes entregamos al anunciante un reporte concreto (ej.: *"420 vistas de pacientes en Santa Cruz y 38 clics directos a tu WhatsApp"*).

---

### 3.3. Facturación Operativa en Bolivia y Escalamiento Fase 2

* **Facturación mensual B2B:** Suscripción fija de **Bs 450/mes** con factura oficial (IVA 13 % + IT 3 % ya descontados en el flujo financiero), cobrada entre el 1 y el 5 de cada mes por **QR Simple o transferencia bancaria** bajo el concepto *"Servicio mensual de publicidad digital y visibilidad en asistente GlucoGuía"*.
* **Escalamiento Fase 2 (Cochabamba y La Paz):** Al superar la base inicial en Santa Cruz, se habilitan dos líneas adicionales sin cobrarle nunca al jubilado:
  1. **Plan Aliado Premium / Multi-sucursal (`Bs 750 – 1.200 / mes`):** Para distribuidores nacionales de insumos de diabetes con segmentación por ciudad o anillo urbano.
  2. **Reportes Agregados de Mercado (B2B):** Informes anónimos y agregados (cero datos personales) sobre disponibilidad y quiebres de stock para importadores y distribuidores.

---

## 4. Guion Corto para Responder al Jurado en 30 Segundos (Defensa Oral)

> **Si el jurado pregunta:** *"¿Cómo facturan y ganan dinero cuando escalen al chatbot de WhatsApp?"*
>
> **Respuesta recomendada (Mía o Carlos Hugo):**  
> *«Exacto: la web que ven hoy es el prototipo funcional a costo cero, pero el modelo financiero de Bs 6.603 y los 3 anunciantes de punto de equilibrio ya están calculados para operar y facturar en el chatbot oficial de WhatsApp.*  
> *Facturamos Bs 450 al mes por QR o transferencia —con factura— a aliados del sector salud como distribuidores de glucómetros y tiras reactivas, laboratorios clínicos o farmacias independientes con delivery en cadena de frío. A ellos les conviene muchísimo porque, a diferencia de Facebook, el 100 % de quienes escriben a GlucoGuía son pacientes diabéticos en Santa Cruz que compran insumos cada mes; con solo 3 clientes nuevos ya recuperan los Bs 450.*  
> *Y dentro de WhatsApp no hacemos spam: cuando el jubilado pregunta, el bot responde primero con la tabla 100 % neutral de precios —en la ventana gratuita de 24 horas de Meta— y, debajo de una línea divisoria claramente marcada como "Espacio Aliado Salud", aparece una recomendación complementaria con enlace directo al WhatsApp del aliado. Así cumplimos con Meta, con la Ley 1737 y mantenemos GlucoGuía siempre gratis para el jubilado.»*
