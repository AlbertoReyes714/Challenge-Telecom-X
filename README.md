# Challenge-Telecom-X
Desafío telecom x
Análisis de Churn en Telecom X
Descripción del Proyecto
Este proyecto tiene como objetivo principal identificar y comprender los factores que influyen en la decisión de los clientes de Telecom X de cancelar sus servicios (Churn). A través de un análisis de datos exhaustivo, desde la carga inicial hasta la exploración y la identificación de patrones, buscamos proporcionar insights valiosos que permitan a la empresa desarrollar estrategias de retención más efectivas.

Contenido
Introducción
Carga y Limpieza de Datos
Análisis Exploratorio de Datos (EDA)
Conclusiones e Insights
Recomendaciones
Análisis de Correlación (Opcional)
1. Introducción
El "churn" o evasión de clientes es un desafío crítico para las empresas de telecomunicaciones, ya que la pérdida de clientes puede impactar significativamente los ingresos y la sostenibilidad a largo plazo. Este análisis busca descubrir patrones y comportamientos que permitan a Telecom X anticipar y mitigar el riesgo de churn, mejorando así la retención de clientes.

2. Carga y Limpieza de Datos
El proceso incluyó:

Carga de Datos: Los datos se importaron desde la API de Telecom X en formato JSON y se transformaron en un DataFrame de Pandas.
Aplanamiento de Columnas Anidadas: Se aplanaron las columnas customer, phone, internet, account, y account_Charges que contenían diccionarios anidados, creando nuevas columnas independientes.
Manejo de Valores Ausentes y Duplicados: Se verificó la ausencia de duplicados y se trataron los valores ausentes: cadenas vacías en Churn se reemplazaron por pd.NA, y account_Charges_Total se convirtió a numérico (float64), manejando errores con errors='coerce'.
Creación de la Columna 'Cuentas_Diarias': Se calculó la facturación diaria dividiendo account_Charges_Monthly por 30.
Estandarización y Transformación a Binario: Varias columnas categóricas (Churn, customer_gender, customer_Partner, customer_Dependents, phone_PhoneService, phone_MultipleLines, internet_OnlineSecurity, internet_OnlineBackup, internet_DeviceProtection, internet_TechSupport, internet_StreamingTV, internet_StreamingMovies, account_PaperlessBilling) se mapearon a formato binario (0 y 1).
3. Análisis Exploratorio de Datos (EDA)
Se realizaron los siguientes análisis:

Análisis Descriptivo: Estadísticas básicas de columnas numéricas.
Distribución de Churn: Se observó un desbalance, con más clientes que no churnean que los que sí.
Churn por Variables Categóricas:
account_Contract: Contratos Month-to-month mostraron una tasa de churn significativamente más alta.
account_PaymentMethod: El método Electronic check se asoció con una mayor proporción de churn.
customer_gender: El género no mostró ser un factor diferenciador.
Churn por Variables Numéricas:
customer_tenure: Clientes con menor antigüedad son más propensos a churnear.
account_Charges_Monthly / Cuentas_Diarias: Clientes que churnean tienen cargos mensuales y diarios promedio más altos.
account_Charges_Total: Clientes que permanecen tienen cargos totales acumulados más altos, consistente con su mayor tenencia.
4. Conclusiones e Insights
Contratos mes a mes son un fuerte indicador de churn.
El método de pago Electronic check está asociado a un mayor churn, sugiriendo posibles problemas.
Clientes nuevos o con poca antigüedad son más vulnerables.
Existe una posible desconexión entre el precio y el valor percibido para clientes que churnean y pagan más mensualmente.
El género no es un factor significativo en la propensión al churn.
5. Recomendaciones
Programas de Fidelización para Contratos a Largo Plazo: Incentivos para migrar a contratos de mayor duración.
Optimizar el Método de Pago 'Electronic Check': Investigar y mejorar la experiencia de usuario con este método.
Estrategias de Retención Temprana: Programas de seguimiento y atención personalizada para nuevos clientes.
Revisión de Estrategia de Precios y Valor Percibido: Ajustar precios o comunicar mejor el valor de los servicios.
Segmentación y Ofertas Personalizadas: Dirigir campañas de retención a segmentos de clientes en riesgo.
6. Análisis de Correlación (Opcional)
Se calculó y visualizó la matriz de correlación de variables numéricas, y se examinaron específicamente las correlaciones con la variable Churn.

Correlaciones con Churn: Las variables con mayor correlación positiva con Churn son account_Charges_Monthly, Cuentas_Diarias, y account_PaperlessBilling. Las de mayor correlación negativa son customer_tenure, account_Charges_Total, internet_OnlineSecurity, y internet_TechSupport.
Número de Servicios Contratados: Se creó una columna num_services para analizar la relación entre la cantidad de servicios contratados y la probabilidad de churn, encontrándose que a menor número de servicios, mayor es la probabilidad de churn.
