# Finanzas

> El valor del dinero en el tiempo, el VAN y la TIR, los estados financieros, el costo de capital y la valoración de empresas, junto con los sistemas que hacen las finanzas de una empresa: el ERP, la facturación electrónica, la tesorería, la conciliación y el cierre automatizados, la planificación, los tableros y el modelo financiero en hoja de cálculo y en Python.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/finanzas/

---

# Tabla de contenido

*Los 20 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/finanzas/temario.html.

## Parte 1 · El valor del dinero en el tiempo

Toda decisión financiera compara dinero de fechas distintas: primero hay que saber moverlo en el tiempo, y saber cómo lo calcula un programa sin perder un centavo.

### 01. El valor del dinero en el tiempo

Por qué un peso de hoy no es igual a uno de mañana, cómo se lleva el dinero al futuro y al presente, y cómo se representa el dinero en un programa.

- Qué estudian las finanzas: decidir hoy con dinero que llega después y con riesgo
- La tostadora de café: la empresa (y los sistemas) que se construyen en todo el curso
- Interés simple e interés compuesto: el interés que gana interés
- Valor futuro y valor presente: VF = VP·(1 + r)ⁿ y su inversa
- La línea de tiempo: dibujar los flujos antes de calcular
- Capitalización continua y la regla del 72
- El dinero en un programa: por qué no se usa `float`, los tipos decimales, los centavos enteros y el redondeo bancario

**Laboratorios**

- Arrastra la tasa y el plazo y mira crecer dos depósitos lado a lado, uno con interés simple y otro con compuesto
- Suma un millón de veces 0,10 en coma flotante y en decimal y mira aparecer el centavo perdido; cambia la regla de redondeo y mira cuánto se desvía un lote de facturas

**Prácticas**

- En una hoja de cálculo (LibreOffice Calc o Google Sheets), calcula el valor futuro de un ahorro mensual con `VF` y luego con la fórmula escrita a mano; después repite la cuenta en Python con `decimal.Decimal`. Qué observar: que las tres dan lo mismo, qué pasa con el signo de los flujos y dónde aparece la diferencia si usas `float`

**La idea clave:** Antes de comparar o sumar dinero, llévalo a la misma fecha; y en un sistema, guárdalo en decimal, nunca en coma flotante.

### 02. Tasas de interés: nominal, efectiva, real y la convención de días

La misma tasa escrita de cinco maneras, la convención de días que usa cada sistema y por qué confundirlas cuesta dinero.

- Tasa nominal, periódica y efectiva anual
- Tasas equivalentes: pasar de mensual a anual y de anual a diaria
- Tasa de interés y tasa de descuento; tasas anticipadas y vencidas
- Inflación y tasa real: la ecuación de Fisher
- Convenciones de días (30/360, real/360, real/365): la regla que el sistema aplica sin avisar
- Cómo leer la tasa de un préstamo, una tarjeta o un depósito: costo total y comisiones
- Las tasas como datos públicos: series oficiales y APIs para descargarlas (la curva de rendimientos a fondo está en Inversiones)

**Laboratorios**

- Conversor de tasas: escribe una tasa nominal con su capitalización y mira la efectiva, la periódica y la real con la inflación que elijas
- Mismo préstamo, tres convenciones de días: cambia la convención y las fechas y mira cuánto cambia el interés de cada período

**Prácticas**

- Descarga de FRED, por su página o por su API gratuita con Python, una serie de tasa de interés y otra de inflación de un mismo país y calcula la tasa real. Qué observar: los períodos en los que la tasa real fue negativa

**La idea clave:** Una tasa sin su período, su capitalización, su convención de días y su inflación no dice nada: conviértela siempre a efectiva y real antes de comparar.

### 03. Anualidades, préstamos y el motor de amortización

Series de pagos iguales o crecientes, las tablas de amortización detrás de cada cuota y cómo las genera un sistema de crédito.

- Anualidades vencidas y anticipadas; perpetuidades y perpetuidades crecientes
- Anualidades crecientes
- El préstamo de la tostadora: cuota fija (sistema francés) y amortización constante (sistema alemán)
- La tabla de amortización: cuánto es interés y cuánto es capital en cada cuota
- Prepagar, refinanciar, períodos de gracia y tasa variable
- El motor de amortización: cómo un sistema genera el calendario, ajusta el centavo de la última cuota y recalcula tras un prepago (el crédito como proceso está en Cómo funciona un banco)

**Laboratorios**

- Simulador de préstamo: cambia monto, tasa, plazo y sistema de amortización y mira la tabla y el gráfico de interés frente a capital
- Prepago: agrega un abono extraordinario en cualquier mes, elige reducir cuota o reducir plazo y mira cómo el motor recalcula el calendario

**Prácticas**

- Arma en una hoja de cálculo la tabla de amortización de un crédito con `PAGO`, `PAGOINT` y `PAGOPRIN`, y escribe la misma tabla con una función de Python de veinte líneas. Qué observar: que la suma de las amortizaciones da el monto prestado y cómo se reparte el centavo de redondeo

**La idea clave:** Un préstamo es una anualidad: la cuota es el valor presente del monto repartido en el tiempo, y el sistema solo tiene que hacer bien la última cuenta.

## Parte 2 · Decidir inversiones

El presupuesto de capital: qué proyectos crean valor, cómo se arma el flujo de caja que lo decide y qué pasa cuando los supuestos fallan.

### 04. VAN, TIR y otros criterios de decisión

El valor actual neto como regla de oro, la TIR como atajo con trampas y cómo los calculan las hojas de cálculo y las librerías.

- El valor actual neto (VAN): sumar los flujos descontados y restar la inversión
- La tasa interna de retorno (TIR): la tasa que hace cero el VAN
- Cómo encuentra la TIR un programa: búsqueda iterativa, valor inicial y cuándo no converge
- El perfil del VAN y las trampas de la TIR: varios cambios de signo, escala y proyectos excluyentes
- TIR modificada, período de recuperación e índice de rentabilidad
- Flujos con fechas irregulares: `VNA.NO.PER` y `TIR.NO.PER`
- La segunda tostadora: el primer proyecto de la empresa

**Laboratorios**

- Perfil del VAN: edita los flujos de un proyecto y mira la curva del VAN contra la tasa y dónde corta el eje (la TIR)
- Newton en vivo: mira las iteraciones con que se busca la TIR, cambia el valor inicial y provoca un flujo con dos TIR o con ninguna

**Prácticas**

- Calcula VAN y TIR de la segunda tostadora con `VNA` y `TIR` en una hoja de cálculo, y luego con `numpy_financial` en Python. Qué observar: que `VNA` descuenta también el primer flujo y cómo corregirlo

**La idea clave:** Acepta un proyecto si su VAN es positivo; usa la TIR solo como resumen, y desconfía de un programa que te da una sola TIR sin avisar.

### 05. Armar el flujo de caja de un proyecto

Qué entra y qué no en el flujo: incrementales, costos hundidos, depreciación, impuestos y capital de trabajo, y de qué sistemas salen esos datos.

- Flujo de caja, no utilidad: por qué la contabilidad no sirve tal cual
- Flujos incrementales, costos hundidos y costos de oportunidad
- Depreciación y escudo fiscal: el módulo de activos fijos del ERP
- Capital de trabajo: el dinero que el proyecto inmoviliza y devuelve al final
- Valor de rescate, vida del proyecto e inflación en el flujo
- Proyectos de vidas distintas: el costo anual equivalente
- De dónde salen los supuestos: ventas del sistema comercial, costos del ERP y cotizaciones de proveedores

**Laboratorios**

- Constructor de flujo de caja: activa o quita cada partida (depreciación, impuestos, capital de trabajo, rescate) y mira cómo cambia el VAN
- El error del costo hundido: incluye o excluye un estudio ya pagado y mira cómo se tuerce la decisión

**Prácticas**

- Construye en una hoja de cálculo el flujo de caja de la segunda tostadora con depreciación lineal y un impuesto del 30 %, separando en una pestaña los supuestos y en otra los cálculos. Qué observar: cuánto del VAN viene del escudo fiscal

**La idea clave:** Solo cuentan los flujos de caja que cambian si tomas la decisión.

### 06. El riesgo del proyecto: sensibilidad, escenarios, simulación y opciones reales

Qué pasa con el VAN si los supuestos fallan, cómo se simula en una hoja o en Python, y cuánto vale poder esperar, ampliar o abandonar.

- Un VAN es tan bueno como sus supuestos
- Análisis de sensibilidad: una variable a la vez y el gráfico de tornado
- Escenarios y tablas de datos: pesimista, base y optimista
- Punto de equilibrio contable y financiero; apalancamiento operativo
- Simular el VAN: diez mil escenarios en una hoja de cálculo y en Python con `numpy` (la teoría de Monte Carlo está en Finanzas cuantitativas)
- Árboles de decisión: decidir por etapas
- Opciones reales: esperar, ampliar o abandonar (la valoración de opciones está en Inversiones y en Finanzas cuantitativas)

**Laboratorios**

- Gráfico de tornado: mueve el rango de cada supuesto y mira cuál mueve más el VAN de la tostadora
- Simulación: elige la distribución de las ventas y del precio del café, corre diez mil escenarios y mira el histograma del VAN y la probabilidad de que sea negativo
- Árbol de decisión: prueba la tostadora a escala pequeña antes de invertir en grande y mira cuánto vale la opción de esperar

**Prácticas**

- Simula el VAN de la segunda tostadora en Python con `numpy` y diez mil escenarios, y repite con la función `ALEATORIO` en una hoja de cálculo. Qué observar: cuánto tarda cada una y si la probabilidad de VAN negativo coincide

**La idea clave:** No preguntes solo cuánto vale el proyecto, sino qué supuesto lo hace perder valor y qué flexibilidad lo protege.

## Parte 3 · Los sistemas del área financiera

Dónde viven los números de una empresa: el ERP, la factura electrónica, la tesorería conectada al banco y el cierre que se concilia solo.

### 07. El ERP: el libro mayor y los módulos que lo alimentan

La partida doble como estructura de datos, el plan de cuentas y cómo cada venta, compra o nómina genera sus asientos sin que nadie los escriba.

- Qué es un ERP: un solo sistema para ventas, compras, inventario, nómina y contabilidad
- La partida doble como estructura de datos: el asiento, la cuenta y la regla de que todo cuadra
- El plan de cuentas, los centros de costo y las dimensiones
- Libro mayor y libros auxiliares: clientes, proveedores, inventario y activos fijos
- Asientos automáticos: la plantilla contable que convierte un documento en un asiento
- Períodos, cierres y por qué un asiento contabilizado no se borra sino que se reversa
- Ejemplos del mercado: SAP S/4HANA, Oracle NetSuite, Microsoft Dynamics 365, Odoo y ERPNext; elegir, implantar y migrar
- La tostadora monta su ERP (cómo se diseñan las tablas está en Bases de datos)

**Laboratorios**

- Registra en el ERP de la tostadora una venta a crédito, una compra de café y una nómina, y mira los asientos que genera cada módulo y cómo se mueven el mayor y los auxiliares
- Rompe el cuadre: intenta un asiento que no cuadra, uno en un período cerrado y uno con una cuenta inexistente, y mira qué validación lo detiene

**Prácticas**

- Lleva un mes de la tostadora en contabilidad de texto plano con *hledger* o *Beancount* (gratuitos) y saca el balance y el estado de resultados con un comando. Qué observar: que cada transacción es un asiento que debe cuadrar y que los estados son solo consultas sobre el libro
- Con un libro contable mínimo en Python (unas pocas tablas en SQLite), registra una factura de venta como lo haría un ERP y genera su asiento automático. Qué observar: qué asiento aparece en contabilidad sin que lo escribas, y cómo lo resuelven ERP de código abierto como Odoo o ERPNext

**La idea clave:** La contabilidad de una empresa es una base de datos de asientos que cuadran; los estados financieros son consultas sobre ella.

### 08. Facturación electrónica, cuentas por cobrar y cuentas por pagar

La factura como documento firmado que valida el fisco, y los procesos de cobrar y pagar automatizados de punta a punta.

- Del papel al XML: qué es una factura electrónica y por qué la exigen los fiscos
- Los modelos: validación previa por la autoridad tributaria, envío posterior y redes de intercambio; el estándar UBL y la norma europea EN 16931
- La firma digital y el código de verificación (la criptografía a fondo está en Criptografía)
- Del pedido al cobro (*order-to-cash*): facturar, cobrar, aplicar el pago y gestionar la mora
- De la compra al pago (*procure-to-pay*): orden de compra, recepción y la conciliación de tres vías
- Leer facturas de proveedores: OCR, extracción con IA y sus errores
- El lote de pagos a proveedores: del archivo al banco por API (los mensajes ISO 20022 y los rieles de pago están en Cómo funciona un banco)

**Laboratorios**

- Decodifica una factura electrónica: haz clic en cada etiqueta del XML y mira qué es (emisor, impuesto, total, firma), cambia un monto y mira cómo falla la validación
- Conciliación de tres vías: cruza órdenes de compra, recepciones y facturas con diferencias de cantidad y precio, ajusta la tolerancia y mira qué facturas pasan solas y cuáles se detienen

**Prácticas**

- Descarga los ejemplos públicos de facturas UBL 2.1 de OASIS y léelos en Python con `lxml`, sacando emisor, impuestos y total. Qué observar: dónde está el total con y sin impuesto y cómo se representan las líneas

**La idea clave:** Una factura electrónica no es un PDF: es un dato estructurado y firmado que el emisor, el cliente y el fisco leen igual, y eso permite automatizar todo lo que viene después.

### 09. Tesorería: la posición de caja, la conexión con los bancos y los pagos

Cuánto dinero tiene la empresa hoy y en cada banco, cuánto tendrá en treinta días y cómo se mueve de forma segura.

- Qué hace la tesorería: liquidez, pagos, financiamiento e inversiones de corto plazo
- La posición de caja diaria: saldos de todos los bancos en una sola pantalla
- La conexión con los bancos: portal, archivo, *host-to-host*, red SWIFT para empresas y APIs bancarias (en una línea; los mensajes están en Cómo funciona un banco)
- El extracto bancario como dato: formatos de estado de cuenta y su lectura automática
- El pronóstico de caja: de las cuentas por cobrar y por pagar a la curva de los próximos noventa días
- Centralizar la caja: *cash pooling* y cuentas concentradoras
- El sistema de tesorería (TMS): ejemplos del mercado como Kyriba, SAP Treasury o GTreasury
- Seguridad de los pagos: doble firma, separación de funciones y el fraude del correo del director (la seguridad a fondo está en Seguridad informática)

**Laboratorios**

- Posición de caja: llegan los extractos de tres bancos durante el día; mira cómo se actualiza la posición y decide qué transferir para cubrir el pago de nómina
- Pronóstico de caja: mueve los días de cobro de los clientes y la fecha de pago del préstamo y mira el día en que la tostadora quedaría en rojo

**Prácticas**

- Toma un ejemplo público de extracto bancario en formato ISO 20022 (`camt.053`) y conviértelo en una tabla con Python. Qué observar: qué campos permiten saber quién pagó y qué factura

**La idea clave:** La tesorería trabaja con la caja de hoy y la de mañana: cada banco conectado y cada cobro bien identificado le ahorran un día de ceguera.

### 10. Conciliación y cierre contable automatizados

Cruzar lo que dice el banco con lo que dice el libro, cerrar el mes en días y no en semanas, y los controles que hacen confiable el resultado.

- Qué es conciliar: dos fuentes que deberían decir lo mismo
- El motor de conciliación: reglas de calce exacto, por tolerancia, uno a muchos y aproximado
- Las partidas sin calce: diferencias de fecha, comisiones, pagos agrupados y errores
- El cierre de mes: provisiones, devengos, depreciación, intercompañías y ajustes
- Cierre rápido y cierre continuo: lo que se automatiza y lo que no
- Controles internos: separación de funciones, aprobaciones y rastro de auditoría (SOX en una línea)
- Automatizar sin integrar: los robots de software (RPA) y cuándo conviene una integración de verdad

**Laboratorios**

- Motor de conciliación: carga el extracto del banco y el auxiliar de la tostadora, activa reglas de calce una por una y mira cuántas partidas quedan sin calzar en cada paso
- Calendario de cierre: arrastra las tareas del cierre, márcalas como automáticas o manuales y mira en cuántos días cierra el mes

**Prácticas**

- Concilia en Python con `pandas` un extracto y un auxiliar de ejemplo: primero por monto y fecha exactos, luego con `merge_asof` y una tolerancia de tres días. Qué observar: qué partidas solo calzan con tolerancia y por qué

**La idea clave:** Conciliar es un problema de calce de datos: primero lo exacto, después lo aproximado, y lo que queda lo revisa una persona.

## Parte 4 · Leer, planear y medir una empresa

Los estados financieros cuentan la historia de la empresa en números; aquí se leen, se publican como datos, se proyectan y se convierten en tableros.

### 11. Los estados financieros y su versión en datos (XBRL)

Balance, estado de resultados y flujo de efectivo: qué dice cada uno, cómo se conectan y cómo se publican para que una máquina los lea.

- El balance general: lo que la empresa tiene, lo que debe y lo que es de los dueños
- El estado de resultados: de las ventas a la utilidad neta
- El estado de flujo de efectivo: operación, inversión y financiamiento
- Cómo se amarran: la utilidad, la caja y el patrimonio; devengado frente a caja
- Las notas y las normas contables (NIIF y US GAAP) en una línea
- XBRL: los estados financieros etiquetados para que una máquina los lea, y las taxonomías
- Enron: cuando los estados financieros cuentan otra historia

**Laboratorios**

- Registra operaciones de la tostadora (vender a crédito, comprar café, pagar el préstamo) y mira moverse los tres estados a la vez
- Del estado al dato: pasa el cursor por un balance y mira la etiqueta XBRL, el período y la unidad detrás de cada cifra

**Prácticas**

- Consulta la API gratuita de SEC EDGAR (`data.sec.gov`, los *company facts*) para una empresa pública y saca en Python sus ventas y su utilidad neta de diez años. Qué observar: que el mismo concepto puede venir con etiquetas distintas según el año

**La idea clave:** La utilidad es una opinión; la caja es un hecho. Lee siempre los tres estados juntos, y si puedes, léelos como datos.

### 12. Análisis financiero: razones y DuPont

Las razones de liquidez, endeudamiento, eficiencia y rentabilidad, cómo se descompone el rendimiento del patrimonio y cómo calcularlas para muchas empresas a la vez.

- Para qué sirven las razones: comparar en el tiempo y contra la industria
- Liquidez, endeudamiento y cobertura de intereses
- Eficiencia: rotación de inventarios, cuentas por cobrar y activos
- Rentabilidad: márgenes, ROA y ROE
- El análisis DuPont: margen por rotación por apalancamiento
- EBITDA: qué mide, qué esconde y por qué tanta gente lo usa
- Calidad de las utilidades: señales de alerta que se pueden programar

**Laboratorios**

- Árbol DuPont: mueve el margen, la rotación o el apalancamiento de la tostadora y mira cambiar el ROE
- Tablero de razones: compara la tostadora con tres empresas ficticias de la industria y encuentra la que esconde un problema de liquidez

**Prácticas**

- Con los datos de EDGAR que descargaste, calcula en Python la razón corriente, el margen neto y el ROE de tres años para cinco empresas de una misma industria y descompón el ROE con DuPont. Qué observar: cuál de los tres factores explica las diferencias entre empresas

**La idea clave:** Una razón sola no dice nada: compárala en el tiempo, contra la industria y descomponla hasta encontrar la causa.

### 13. Planificación financiera, presupuesto y capital de trabajo

Proyectar los estados, armar el presupuesto con impulsores, saber cuándo faltará caja y qué plataformas se usan para planear.

- Estados proyectados: el método del porcentaje de ventas y el financiamiento externo necesario
- Crecimiento interno, crecimiento sostenible y por qué crecer consume caja
- El ciclo de conversión de efectivo: inventario, cobro y pago
- Presupuesto de caja mes a mes y financiamiento de corto plazo: líneas de crédito, *factoring* y crédito de proveedores
- El presupuesto por impulsores (*driver-based*): pocas variables de negocio que mueven todo el plan
- Plan frente a real: el análisis de variaciones y el pronóstico continuo
- Plataformas de planificación (FP&A): de la hoja de cálculo compartida a ejemplos del mercado como Anaplan, Workday Adaptive Planning u Oracle EPM

**Laboratorios**

- Ciclo de conversión de efectivo: arrastra los días de inventario, de cobro y de pago y mira cuánta caja inmoviliza la tostadora
- Presupuesto por impulsores: mueve el número de clientes, el precio del kilo y el costo del café verde y mira el estado de resultados y la caja de doce meses recalculados

**Prácticas**

- Arma un presupuesto de caja de doce meses para la tostadora con ventas estacionales, con una hoja de supuestos separada de la de cálculo. Qué observar: en qué mes se necesita la línea de crédito aunque el año cierre con utilidad

**La idea clave:** Planificar es saber con meses de anticipación cuándo te faltará caja; un buen modelo de plan cambia con unos pocos impulsores, no con cien celdas.

### 14. Datos y tableros financieros: del ERP al indicador

Cómo se sacan los datos del ERP, se ordenan en un almacén, se definen una sola vez los indicadores y se arman los tableros que mira la gerencia.

- Por qué el reporte del ERP no basta: varias fuentes, historia y preguntas nuevas
- Extraer, cargar y transformar: del libro mayor al almacén de datos (a fondo en Ingeniería de datos)
- El modelo dimensional de las finanzas: hechos de asientos y dimensiones de cuenta, fecha, centro de costo y cliente
- Una sola definición por indicador: la capa semántica y el diccionario de métricas
- Diseñar el tablero financiero: qué va arriba, qué se compara y qué alerta
- Herramientas de inteligencia de negocios: ejemplos del mercado como Power BI, Tableau y Looker Studio, y Metabase o Superset de código abierto
- IA en el área financiera: preguntas en lenguaje natural, detección de anomalías y sus límites

**Laboratorios**

- Arma el tablero de la tostadora: arrastra indicadores (ventas, margen, días de cobro, caja) al lienzo, elige la comparación (contra el plan o el año anterior) y mira qué historia cuenta
- Dos definiciones del margen: calcula el margen con y sin fletes en dos tableros y mira cómo dos gerentes llegan a la reunión con números distintos

**Prácticas**

- Con Python (pandas y Plotly), lee un archivo SQLite con el libro de la tostadora y arma un tablero de ventas y margen mensual, como el que harías en una herramienta como Metabase. Qué observar: cuánto cambia el resultado si filtras por fecha de factura o por fecha de cobro

**La idea clave:** Un indicador se define una sola vez, cerca de los datos; el tablero solo lo muestra.

## Parte 5 · Costo y estructura de capital

Cuánto cuesta el dinero de los acreedores y de los dueños, qué mezcla de los dos conviene y de dónde se saca.

### 15. El costo de capital (WACC)

Qué rendimiento exigen acreedores y accionistas, cómo se combinan en la tasa de descuento y de qué datos públicos se estima.

- Riesgo y rendimiento: por qué el inversionista exige más por arriesgar más
- El costo de la deuda antes y después de impuestos
- El costo del capital propio con el modelo de Gordon y con el CAPM: tasa libre de riesgo, beta y prima de mercado (la derivación está en Finanzas cuantitativas)
- El costo promedio ponderado de capital (WACC)
- Beta apalancada y desapalancada: la fórmula de Hamada
- Estimar la beta con datos: regresión de rendimientos, período, frecuencia y el índice elegido
- Una tasa por proyecto y la prima de riesgo país en mercados emergentes

**Laboratorios**

- Calculadora de WACC: mueve la mezcla de deuda y capital, la tasa de impuestos y la beta y mira la tasa resultante
- Beta en vivo: cambia la ventana, la frecuencia de los datos y el índice de referencia y mira cómo se mueve la beta estimada de una empresa simulada

**Prácticas**

- Con las tablas públicas de Aswath Damodaran (betas por industria y primas de riesgo por país), estima el costo de capital de una empresa de alimentos de tu país; luego estima una beta con precios públicos y `statsmodels`. Qué observar: cuánto pesa la prima de riesgo país y cuánto cambia la beta con la ventana

**La idea clave:** Descuenta cada proyecto con el costo de oportunidad de su riesgo, y recuerda que la beta es una estimación, no un dato.

### 16. Estructura de capital, dividendos y cómo se consigue el dinero

Modigliani y Miller, los impuestos y el costo de quebrar, qué hacer con las utilidades y de dónde sacar capital, de un crédito a una oferta pública.

- Apalancamiento financiero: la deuda amplifica ganancias y pérdidas
- Modigliani y Miller, sin y con impuestos: el valor del escudo fiscal
- Costos de quiebra, de agencia y las teorías del equilibrio y del orden jerárquico
- Retener o repartir: dividendos, recompras y por qué en la práctica sí importan
- Las fuentes: crédito bancario, bonos, arrendamiento, capital de riesgo y la oferta pública inicial (el precio de un bono está en Inversiones; la operación de la emisión, en Sociedades de corretaje)
- Financiamiento digital: préstamos en línea con datos del ERP, *factoring* en plataformas y financiamiento colectivo
- La crisis de 2008 como lección de apalancamiento

**Laboratorios**

- Mueve la razón deuda/capital de la tostadora y mira el WACC, el valor de la empresa y la probabilidad de dificultades en la misma gráfica
- Dividendo o recompra: reparte la misma caja de las dos maneras y mira el precio por acción, el número de acciones y la riqueza del accionista

**La idea clave:** La deuda crea valor por el escudo fiscal hasta que el riesgo de no poder pagarla lo destruye; repartir dinero no crea valor, lo crean los proyectos.

## Parte 6 · Valorar una empresa con un modelo

Todo lo anterior se junta en un modelo financiero bien construido, en hoja de cálculo o en código, para responder cuánto vale la empresa.

### 17. El modelo financiero: de la hoja de cálculo a Python

Cómo se construye un modelo que otros puedan leer, probar y cambiar, y cuándo conviene pasarlo a código.

- Qué es un modelo financiero: supuestos, cálculos y resultados separados
- Buenas prácticas en la hoja de cálculo: un supuesto en un solo lugar, fórmulas consistentes por fila y verificaciones de cuadre
- Errores famosos de hoja de cálculo: el caso de Reinhart y Rogoff y lo que enseña
- El mismo modelo en Python: funciones, tablas con `pandas` y escenarios como parámetros
- Probar un modelo: pruebas automáticas, casos conocidos y verificaciones de cuadre
- Versionar y revisar un modelo con Git como si fuera código
- Cuándo seguir en la hoja de cálculo y cuándo pasar a código

**Laboratorios**

- Caza de errores: un modelo de la tostadora con cinco errores sembrados (una referencia rota, un supuesto escrito a mano, un signo cambiado); actívalos uno por uno y mira cómo los detectan las verificaciones de cuadre
- Hoja y código lado a lado: cambia un supuesto en la hoja y mira la misma línea del código de Python y el mismo resultado

**Prácticas**

- Pasa a Python el flujo de caja de la segunda tostadora que armaste en la hoja de cálculo y escribe tres pruebas con `pytest` (que el balance cuadre, que el VAN coincida con la hoja y que un flujo nulo dé VAN cero). Qué observar: qué error de la hoja aparece al compararla con el código

**La idea clave:** Un modelo es software: se separan los supuestos, se prueba, se versiona y se revisa antes de decidir con él.

### 18. Valoración por flujo de caja descontado (DCF)

Proyectar el flujo libre, descontarlo con el WACC y sumar un valor terminal: el método que usan los analistas, armado como modelo.

- El flujo de caja libre de la empresa (FCFF) y del accionista (FCFE)
- Proyectar ventas, márgenes e inversión desde los datos históricos
- El valor terminal: crecimiento perpetuo y múltiplo de salida
- Del valor de la empresa (*enterprise value*) al valor del patrimonio
- Sensibilidad al WACC y al crecimiento: la tabla de doble entrada
- Errores comunes: un valor terminal que pesa el 90 % y crecimientos imposibles
- La tostadora recibe una oferta de compra

**Laboratorios**

- Modelo DCF de la tostadora: cambia crecimiento, margen, WACC y crecimiento terminal y mira cuánto del valor viene del valor terminal
- Tabla de sensibilidad: arrastra el WACC y el crecimiento perpetuo y mira el mapa de calor del precio por acción

**Prácticas**

- Construye en Python un DCF de cinco años para una empresa pública con sus datos de EDGAR y compáralo con su capitalización de mercado. Qué observar: qué crecimiento perpetuo implica el precio actual

**La idea clave:** Una empresa vale el valor presente de la caja que puede generar; el modelo solo hace explícitos tus supuestos.

### 19. Valoración relativa: múltiplos y comparables

Valorar por comparación: P/U, EV/EBITDA, precio sobre valor en libros, cómo elegir buenos comparables y de qué datos salen.

- La idea: empresas parecidas deberían valer parecido
- Múltiplos de patrimonio: precio/utilidad y precio/valor en libros
- Múltiplos de empresa: EV/EBITDA y EV/ventas
- Elegir comparables: industria, tamaño, crecimiento y riesgo, y los códigos de clasificación industrial
- Transacciones precedentes y la prima de control
- Qué dice un múltiplo sobre el crecimiento y el riesgo implícitos
- DCF y múltiplos juntos: el campo de fútbol de la valoración

**Laboratorios**

- Elige los comparables de la tostadora de una lista de diez empresas ficticias y mira cómo cambia el rango de valor
- Del P/U al crecimiento implícito: mueve el múltiplo y mira qué crecimiento y qué costo de capital supone

**Prácticas**

- Filtra en EDGAR las empresas de un mismo código SIC, descarga sus ventas y utilidades y calcula en Python la mediana de sus múltiplos. Qué observar: cuánto cambia la mediana si quitas la empresa más grande

**La idea clave:** Un múltiplo es un DCF comprimido: úsalo sabiendo qué crecimiento y qué riesgo está suponiendo.

### 20. Fusiones, adquisiciones y creación de valor

Cuándo una compra crea valor, cuánto pagar por las sinergias, qué pasa con los sistemas al juntar dos empresas y cómo medir si una empresa crea valor año a año.

- ROIC frente a WACC: crear valor es rendir más de lo que cuesta el capital; el EVA
- Por qué se compran empresas: sinergias de costos, de ingresos y financieras
- Cuánto pagar: el valor de la sinergia y quién se la queda; pagar con caja o con acciones
- La revisión previa (*due diligence*) en un cuarto de datos virtual
- Integrar dos empresas es integrar dos ERP: plan de cuentas, migración y el costo que nadie presupuesta
- Compras apalancadas (LBO) en una línea; AOL y Time Warner: la fusión que destruyó valor
- Cierre: la tostadora, del primer préstamo y su ERP a la oferta de compra

**Laboratorios**

- Negociación de la compra: mueve la prima pagada, las sinergias esperadas y el costo de integrar los sistemas, y mira cuánto valor se queda el comprador y cuánto el vendedor
- ROIC frente a WACC: haz crecer la tostadora con distintos retornos sobre el capital y mira si el crecimiento crea o destruye valor

**La idea clave:** Crecer solo crea valor si el capital invertido rinde más que su costo; en una fusión, la sinergia suele quedársela el que vende y el costo de integrar sistemas, el que compra.
