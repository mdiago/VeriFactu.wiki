# VeriFactu Wiki

Esta biblioteca tiene como objetivo facilitar la generación, conservación y envío de registros de facturación a la AEAT, cumpliendo con los requisitos del sistema VERI*FACTU.

VERI*FACTU es un sistema diseñado para combatir el fraude fiscal, centrado específicamente en la gestión del IVA/IGIC. 

Se trata de un sistema cuya finalidad es combatir el fraude fiscal, y por lo tanto en eso se basan sus especificaciones. Concretamente, se circunscribe al ámbito del IVA / IGIC. 

### ¿Qué es VERI*FACTU?

VERI*FACTU **no** es un sistema de facturación electrónica, como EDIFACT o Facturae. Tampoco incluye:
- Información sobre retenciones (IRPF, obras, etc.).
- Detalles de vencimientos.
- Datos a nivel de línea sobre bienes y servicios facturados.
- Información sobre pedidos de venta o de compra.

Por lo tanto **no se trata de una especificación más de factura electrónica**. Se trata de un detalle de líneas que recogen las distintas bases imponibles, tipos y cuotas tributarias, las cuales deben ser comunicadas en tiempo real a la AEAT, el cual es inalterable respecto a los siguientes datos:

1. NIF del emisor.
2. Numero de factura y serie.
3. Fecha de expedición de la factura.
4. Tipo de factura.
5. Cuota total.
6. Importe total.
7. Fecha, hora y huso horario de generación del registro.

Así como respecto al orden de generación de los documentos. VERI*FACTU utiliza tecnología Blockchain para garantizar la inalterabilidad de los registros. Cada registro incluye la huella del anterior, creando una cadena segura e ininterrumpida de datos. 

Esta se trata de la segunda aplicación de esta tecnología en España a nivel tributario, tras el proyecto Batuz iniciado en el ámbito foral del País Vasco hace ya un tiempo.

***No todo el mundo está obligado a utilizar el sistema definido en esta nueva normativa:***

**No obligados:** Si está en el SII, si no actúa como empresario (alquiler de locales o viviendas por parte de particulares...) o si emite facturas en papel, word, excel... sin el uso de ningún sistema informático.

Si es un empresario no acogido al SII que utiliza un sistema informático para la emisión de sus facturas, este sistema tiene que cumplir con lo establecido en VERI * FACTU.

Respecto a los **plazos de adopción** los desarrolladores tenemos hasta el **29 de julio de 2025** para adaptar nuestros sistemas. En cuanto a los empresarios, empresas a partir del **1 de enero de 2026** y autónomos a partir del **1 de julio de 2026**.

**Plazos de adopción:**
- **Desarrolladores:** hasta el **29 de julio de 2025**.
- **Empresarios:**  
  - Empresas: a partir del **1 de enero de 2027**.  
  - Autónomos: a partir del **1 de julio de 2027**.

**Sanciones**

- **Desarrolladores:** 

   **150.000 euros** por cada ejercicio económico en el que se hayan producido ventas de estos sistemas.
   Esta sanción se aplica **por cada tipo de sistema distinto** que constituya una infracción.
   
   **1.000 euros** por sistema informático comercializado sin la certificación o declaración responsable correspondiente.


- **Empresas:** 

   Tener un sistema informático que **no cumple** con los requisitos establecidos por la normativa. Usar sistemas que deban estar certificados y **no lo    estén**, o que hayan sido **alterados o modificados** tras su certificación. **50.000 euros** por cada ejercicio económico en el que se haya hecho uso de dicho sistema.

## Tabla de contenidos

A continuación, se detallan los apartados principales de esta documentación:

[Configuración](#config)  
[Sistema de archivos](#files)  
[Operaciones envío](#messages) 

[Operaciones envío lotes](#batch)

[Operaciones cadena de bloques](#blockchain)  
[Operaciones huella](#hash)  
[Operaciones código QR](#qr)  
[Control de flujo](#fc)

[Validación de NIF](#vnf)

[Validación de NIF por lotes](#vnfs)

[Validación de números de IVA intracomunitarios](#vue)

[Trabajo con diferentes certificados por OT o configuraciones distintas](#st) 

[API REST](#api)
  
[Ejemplos altas](#sampentr) 

* [Factura normal régimen general](#sampentrgral) 
* [Factura simplificada](#sampentrsimp)
* [Factura recargo de equivalencia](#sampentrrec)
* [Factura rectificativa](#sampentrrect)
* [Factura rectificativa sustitutiva](#sampentrrectsust)
* [Factura a la Administración con IVA diferido](#sampentradmondif)
* [Factura operación No Sujeta artículo 7, 14, otros.](#sampentrnsart714)
* [Factura operación No Sujeta por Reglas de localización.](#sampentrnsloc)
* [Factura con Suplidos.](#sampentrnssuplidos)
* [Factura exenta articulo 20 LIVA (Exenciones en operaciones interiores).](#sampentrex20)
* [Factura exenta articulo 25 LIVA (Entrega intracomunitaria).](#sampentrex25)
* [Factura a cliente con VAT number de la UE](#sampentrtxidue)
* [Factura a cliente con pasaporte como identificador](#sampentrtxidpassport)
* [Factura a cliente otro documento probatorio como identificador](#sampentrtxidother)
* [Factura IGIC Canarias](#sampentrigic)
* [Factura REBU (Régimen especial de los bienes usados, objetos de arte, antigüedades y objetos de colección)](#sampentrrebu)
* [Factura Exportación](#sampentrexport)
* [Factura Exportación (Canarias)](#sampentrexportcan)
* [Factura Entrega de Bienes Depósito Distinto del Aduanero (DDA)](#sampentrdda)
* [Factura emitida REAGYP](#sampentrreagyp)
* [Factura emitida Inversión del Sujeto Pasivo](#sampentrisp)
* [Factura emitida regímenes previstos en el Capítulo XI del Título IX (OSS e IOSS)](#sampentross)
* [Factura emitida en sustitución de factura simplificada](#sampentrf3)


[Interoperabilidad COM](#comiterop) 

[Interoperabilidad COM - Ejemplo Factura con Inversión del Sujeto Pasivo](#comiteropfraisp) 

[Interoperabilidad COM - Ejemplo Factura Recargo de Equivalencia](#comiteropfrareq) 

[Interoperabilidad COM - Ejemplo Factura Exenta](#comiteropfraex) 

[Interoperabilidad COM - Ejemplo Factura Rectificativa](#comiteropfrarec) 

[Interoperabilidad COM - Ejemplo Factura Rectificativa por Sustitución](#comiteropfrarecs)

[Interoperabilidad COM - Ejemplo Anulación Factura](#comiteropfraanul)  

[Reenvío de una factura no enviada por fallo en las comunicaciones](#resend)

[Subsanación de registros de facturación enviados](#checkerror)

[Reenvío por incidencia técnica de un registro no enviado previamente](#entryTI)

[Consulta de datos AEAT](#queries)

[Paso a producción del sistema](#reset)

[Exportación de registros de facturación](#invoiceperiodexport)

[Registros de una exportación de facturación](#invoiceperiodexportfile)

[Utilidades para sistemas NO VERI*FACTU - Firma Xades registros](#sign)

[Comprobación de errores](#checkerr)

[Funcionamiento como sistema NO VERI*FACTU](#noverifactu) 
 
<a name="config"/>

## Configuración

El acceso a la parametrización del sistema se realiza mediante la propiedad estática `Settings.Current`, podemos acceder y establecer sus valores en tiempo de ejecución, o podemos guardarlo en el disco y editarlas desde el archivo de configuración cuando el software no se esté ejecutando. Para guardar la configuración en el disco debemos utilizar el método estático `Save` de la clase `Settings`:

```C#

Settings.Save();

```

La configuración del sistema se almacena en un archivo xml que tiene por defecto el nombre de 'Settings.xml'. La ubicación por defecto del archivo de configuración se encuentra en la siguiente carpeta del sistema: 

```C#

// Carpeta del sistema dónde se ubica el archivo Settings.xml
var settingsFolder = Environment.GetFolderPath(Environment.SpecialFolder.CommonApplicationData) + 
System.IO.Path.DirectorySeparatorChar + "VeriFactu";

```

Por lo general en sistemas Windows `'C:\ProgramData\VeriFactu'` y en sistemas linux `'/usr/share/VeriFactu'`. A partir de la release 1.0.68 la ubicación por defecto se puede personalizar.

### Directorio de trabajo

Por defecto, VeriFactu utiliza como directorio de trabajo la carpeta `VeriFactu` situada dentro del directorio común de datos de aplicaciones del sistema operativo (`CommonApplicationData`).

Es posible modificar este directorio mediante la propiedad estática `VeriFactuEnvironment.Path`.

El directorio de trabajo debe establecerse **antes de acceder por primera vez a `Settings.Current` o utilizar cualquier otra funcionalidad de la biblioteca que provoque su inicialización**.

Por ejemplo:

```csharp
// Establece el directorio de trabajo de VeriFactu
VeriFactuEnvironment.Path = @"C:\MiAplicacion\VeriFactu";

// A partir de este momento se puede acceder a la configuración
Settings.Current.CertificatePath = @"C:\CERTIFICADO.pfx";
Settings.Current.CertificatePassword = "password";

// Guarda la configuración
Settings.Save();
```

Al establecer un directorio de trabajo diferente, VeriFactu utilizará dicha ubicación como base para su configuración y para los distintos archivos persistentes gestionados por la biblioteca.

Por ejemplo:

```text
C:\MiAplicacion\VeriFactu\
│
├── Settings.xml
├── Blockchains\
├── EventChains\
├── Invoices\
├── Events\
├── Inbox\
├── Outbox\
└── Log\
```

> **Importante:** `VeriFactuEnvironment.Path` debe establecerse al inicio de la aplicación y antes del primer acceso a la configuración de VeriFactu. Una vez inicializada la biblioteca, no debe modificarse el directorio de trabajo durante la ejecución.

El cambio del directorio de trabajo debe entenderse como el cambio de ubicación del conjunto de datos persistentes gestionados por VeriFactu. Por tanto, no debe utilizarse para alternar arbitrariamente entre diferentes ubicaciones durante el funcionamiento de un mismo sistema informático.

Si se modifica la ubicación de una instalación existente, deberán conservarse de forma coherente los archivos que forman parte del estado persistente de la biblioteca, especialmente la configuración y las cadenas de registros.

En general, se recomienda utilizar un **único directorio de trabajo estable para cada instalación** del sistema informático.


Las distintas variables de configuración resultan resumidas en la siguiente tabla:


Propiedad | Descripción
-- | --
BlockchainPath | Ruta al directorio que actúa como almacén de las distintas cadenas de registros de facturación por emisor.
CertificatePassword | Password del certificado. Este valor sólo es necesario si tenemos establecido el valor para CertificatePath y el certificado tiene clave de acceso. Sólo se utiliza en los certificados cargados desde el sistema de archivos.
CertificatePath | Ruta al archivo del certificado a utilizar. Sólo se utiliza en los certificados cargados desde el sistema de archivos.
CertificateSerial | Número de serie del certificado a utilizar. Mediante este número de serie se selecciona del almacén de certificados de Windows el certificado con el que realizar las comunicaciones.
CertificateThumbprint | Hash o huella digital del certificado a utilizar. Mediante esta huella digital se selecciona del almacén de certificados de Windows el certificado con el que realizar las comunicaciones.
DisableBlockchainDelete | Desactiva la funcionalidad de deshacer la inserción en la cadena de registros de facturación. Esta opción resulta de utilidad en entornos de elevada concurrencia donde la eliminación del último eslabón puede provocar problemas de sincronización.
DisableEventChainDelete | Desactiva la funcionalidad de deshacer la inserción en la cadena de registros de eventos.
EventChainPath | Ruta al directorio que actúa como almacén de las distintas cadenas de registros de eventos por emisor utilizadas en sistemas NO VERI*FACTU.
EventPath | Ruta al directorio que actúa como almacén de los registros de eventos generados por el sistema.
IDVersion | Identificación de la versión actual del esquema o estructura de información utilizada para la generación y conservación/remisión de los registros de facturación. Este campo forma parte del detalle de las circunstancias de generación de los registros de facturación. Alfanumérico(3) L15: 1.0, versión actual del esquema utilizado.
InboxPath | Ruta al directorio que actúa como bandeja de entrada. En este directorio se almacenan los mensajes recibidos de la AEAT.
InvoicePath | Ruta al directorio que actúa como almacén de los registros de facturación emitidos por emisor.
IsNotVerifactu | Indica si el sistema funciona en modo NO VERIFACTU. Si el valor es nulo o vacío, el sistema funciona en modo VERIFACTU. Cualquier valor no vacío activa el funcionamiento como sistema NO VERI*FACTU.
LoggingEnabled | Indica si está activado el log de mensajes del sistema.
LogPath | Ruta al directorio que actúa como almacén del registro de mensajes del sistema.
OutboxPath | Ruta al directorio que actúa como bandeja de salida. En este directorio se almacena una copia de los envíos realizados a la AEAT.
SistemaInformatico | Datos identificativos y características del sistema informático de facturación.
Api | Configuración de los servicios de la API REST de VeriFactu de Irene Solutions.
SkipNifAeatValidation | Indica si se omite la validación en línea de NIF con la AEAT.
SkipViesVatNumberValidation | Indica si se omite la validación en línea en el censo VIES de los números de IVA intracomunitarios.
VeriFactuEndPointPrefix | EndPoint del web service de la AEAT utilizado para la remisión de registros de alta y anulación mediante VERI*FACTU.
VeriFactuEndPointReqPrefix | EndPoint del web service de la AEAT utilizado para la remisión de registros de facturación por requerimiento en sistemas NO VERI*FACTU.
VeriFactuEndPointValidatePrefix | EndPoint del servicio de la AEAT utilizado para la validación de VERI*FACTU.
VeriFactuHashAlgorithm | Algoritmo utilizado para el cálculo de la huella de los registros. Alfanumérico(2) L12. Por defecto se utiliza SHA-256.
VeriFactuHashInputEncoding | Codificación del texto de entrada utilizado para el cálculo de la huella. Por defecto UTF-8.


Las propiedades del bloque `SistemaInformatico` de la clase Settings son las siguientes:

| Propiedad  | Descripción |
| ------------- | ------------- |
| NombreRazon| Nombre productor sistema. Alfanumérico (120). |
| NIF| NIF productor sistema. FormatoNIF(9). |
| NombreSistemaInformatico| Nombre dado por el productor al sistema informático de facturación utilizado. Alfanumérico (30). |
| IdSistemaInformatico| Código ID del sistema informático de facturación utilizado. Alfanumérico(2). |
| Version| Identificación de la Versión del sistema de facturación utilizado. Alfanumérico(50). |
| NumeroInstalacion| Número de instalación del sistema informático de facturación (SIF) utilizado. Deberá distinguirlo de otros posibles SIF utilizados para realizar la facturación del obligado a expedir facturas, es decir, de otras posibles instalaciones de SIF pasadas, presentes o futuras utilizadas para realizar la facturación del obligado a expedir facturas, incluso aunque en dichas instalaciones se emplee el mismo SIF de un productor. Alfanumérico(100). |
| `TipoUsoPosibleSoloVerifactu` | Especifica si para cumplir el Reglamento el sistema informático de facturación sólo puede funcionar exclusivamente como VERI*FACTU. Alfanumérico (1) L4: `S`: Sí / `N`: No. La biblioteca soporta tanto el funcionamiento VERI*FACTU como NO VERI*FACTU, por lo que su valor por defecto es `N`. |
| `TipoUsoPosibleMultiOT`| Especifica si el sistema informático de facturación permite llevar independientemente la facturación de varios obligados tributarios (valor "S") o solo de uno (valor "N"). Obligatorio en registros de facturación de alta y de anulación, y opcional en registros de evento.  Alfanumérico (1) L4: S: Sí / N: No. En el caso de esta biblioteca siempre debe ser `S`. |
| IndicadorMultiplesOT| Indicador de que el sistema informático, en el momento de la generación de este registro, está soportando la facturación de más de un obligado tributario. Este valor deberá obtenerlo automáticamente el sistema informático a partir del número de obligados tributarios contenidos y/o gestionados en él en ese momento, independientemente de su estado operativo (alta, baja...), no pudiendo obtenerse a partir de otra información ni ser introducido directamente por el usuario del sistema informático ni cambiado por él. El valor "N" significará que el sistema informático solo contiene y/o gestiona un único obligado tributario (de alta o de baja o en cualquier otro estado), que se corresponderá con el obligado a expedir factura de este registro de facturación. En cualquier otro caso, se deberá informar este campo con el valor "S". Obligatorio en registros de facturación de alta y de anulación, y opcional en registros de evento.   |

Los parámetros de configuración de `Api` permiten establecer los distintos EndPoints utilizados para la comunicación con la API REST de VeriFactu de Irene Solutions:

Propiedad | Descripción
-- | --
EndPointCreate | EndPoint utilizado para el envío y creación de un registro de facturación.
EndPointCancel | EndPoint utilizado para la generación y envío de un registro de anulación de una factura.
EndPointGetQrCode | EndPoint utilizado para obtener el código QR correspondiente a una factura.
EndPointGetSellers | EndPoint utilizado para obtener la relación de emisores asociados al usuario de la API.
EndPointGetRecords | EndPoint utilizado para obtener registros de facturación mediante la API.
EndPointValidateNIF | EndPoint utilizado para validar un NIF mediante el servicio de validación de la API.
EndPointGetAeatInvoices | EndPoint utilizado para consultar los registros de facturación existentes en la AEAT.
EndPointGetFilteredList | EndPoint utilizado para obtener una relación filtrada de registros de facturación.
EndPointCreateBatch | EndPoint utilizado para el envío de registros de facturación por lotes.
EndPointValidateNIFs | EndPoint utilizado para realizar la validación de varios NIF mediante una única petición.
EndPointValidateViesVatNumber | EndPoint utilizado para validar un número de identificación a efectos de IVA (VAT Number) en el censo VIES de operadores intracomunitarios.
ServiceKey | Clave de servicio utilizada para la autenticación de las peticiones realizadas a la API REST.

### Cambio del directorio de trabajo

Por defecto, la biblioteca utiliza como directorio de trabajo la carpeta `VeriFactu` ubicada dentro del directorio común de datos de aplicaciones del sistema operativo (`CommonApplicationData`).

Es posible modificar esta ubicación mediante la propiedad estática `VeriFactuEnvironment.Path`:

```csharp
VeriFactuEnvironment.Path = @"C:\MiAplicacion\VeriFactu";
```

El directorio indicado se utilizará como ubicación base para el archivo `Settings.xml` y, en una configuración por defecto, para los distintos directorios utilizados por la biblioteca:

```text
C:\MiAplicacion\VeriFactu\
│
├── Settings.xml
├── Blockchains\
├── EventChains\
├── Invoices\
├── Events\
├── Inbox\
├── Outbox\
└── Log\
```

La propiedad `VeriFactuEnvironment.Path` debe establecerse **antes del primer acceso a `Settings.Current` y antes de utilizar cualquier funcionalidad de la biblioteca que provoque la inicialización de la configuración**.

Por ejemplo:

```csharp
// Establecemos el directorio de trabajo antes de inicializar VeriFactu.
VeriFactuEnvironment.Path = @"C:\MiAplicacion\VeriFactu";

// A partir de este momento podemos acceder a la configuración.
var settings = Settings.Current;
```

Si el directorio indicado no existe, la biblioteca lo crea automáticamente.

> **Importante:** El directorio de trabajo forma parte de la configuración de la instalación y debe permanecer estable durante su funcionamiento. No debe modificarse una vez inicializada la biblioteca.

El cambio de `VeriFactuEnvironment.Path` no debe confundirse con la modificación individual de las distintas rutas existentes en `Settings`. Al crear una configuración nueva, VeriFactu establece automáticamente dichas rutas a partir del directorio de trabajo:

```csharp
InboxPath      = Path.Combine(VeriFactuEnvironment.Path, "Inbox");
OutboxPath     = Path.Combine(VeriFactuEnvironment.Path, "Outbox");
BlockchainPath = Path.Combine(VeriFactuEnvironment.Path, "Blockchains");
EventChainPath = Path.Combine(VeriFactuEnvironment.Path, "EventChains");
InvoicePath    = Path.Combine(VeriFactuEnvironment.Path, "Invoices");
EventPath      = Path.Combine(VeriFactuEnvironment.Path, "Events");
LogPath        = Path.Combine(VeriFactuEnvironment.Path, "Log");
```

En instalaciones existentes debe prestarse especial atención al cambiar el directorio de trabajo. La configuración, las cadenas de registros y el resto de información persistente forman parte del estado de la instalación y deben mantenerse de forma coherente.

Por este motivo, se recomienda utilizar **un único directorio de trabajo estable para cada instalación del sistema informático de facturación**.

<a name="files"/>

## Sistema de archivos

La biblioteca utiliza el sistema de archivos para conservar la información necesaria para su funcionamiento.

Entre otros datos, se almacenan los mensajes XML enviados y recibidos de la AEAT, los registros de facturación de alta y anulación de forma individual, las cadenas de registros de facturación, los registros y cadenas de eventos utilizados en sistemas NO VERI*FACTU y, cuando se encuentra activado, el log de funcionamiento del sistema.

El directorio de trabajo utilizado por defecto es la carpeta `VeriFactu` situada dentro del directorio común de datos de aplicaciones del sistema operativo:

```csharp
// Directorio de trabajo por defecto
var path = Environment.GetFolderPath(
    Environment.SpecialFolder.CommonApplicationData) +
    System.IO.Path.DirectorySeparatorChar + "VeriFactu";
```

Por lo general, en sistemas Windows será:

```text
C:\ProgramData\VeriFactu
```

y en sistemas Linux:

```text
/usr/share/VeriFactu
```

Como se ha indicado en el apartado de configuración, esta ubicación puede modificarse estableciendo `VeriFactuEnvironment.Path` antes de la inicialización de la biblioteca.

Las subcarpetas de datos utilizadas por defecto son:

| Directorio | Descripción |
| --- | --- |
| `Inbox` | Mensajes XML recibidos de la AEAT. |
| `Outbox` | Mensajes XML enviados a la AEAT. |
| `Blockchains` | Archivos CSV utilizados para la persistencia de las cadenas de registros de facturación. |
| `Invoices` | Registros de facturación de alta y anulación almacenados individualmente en formato XML. |
| `EventChains` | Archivos CSV utilizados para la persistencia de las cadenas de registros de eventos de los sistemas NO VERI*FACTU. |
| `Events` | Registros de eventos generados por los sistemas NO VERI*FACTU, almacenados individualmente en formato XML. |
| `Log` | Mensajes generados por el sistema de logging, almacenados en archivos de texto. |

Por tanto, utilizando la configuración por defecto, la estructura general del directorio de trabajo es la siguiente:

```text
VeriFactu
│
├── Settings.xml
│
├── Inbox
├── Outbox
│
├── Blockchains
├── Invoices
│
├── EventChains
├── Events
│
└── Log
```

### Organización por emisor

La información correspondiente a los registros de facturación y de eventos se mantiene separada para cada obligado tributario mediante su identificador fiscal.

Las cadenas de registros de facturación se almacenan dentro de `Blockchains` en un directorio correspondiente a cada emisor:

```text
Blockchains
└── {NIF_EMISOR}
    ├── _{NIF_EMISOR}.csv
    ├── 202609.csv
    └── ...
```

Los registros de facturación almacenados individualmente se organizan dentro de `Invoices` utilizando la estructura **Emisor > Año**:

```text
Invoices
└── {NIF_EMISOR}
    └── 2026
        ├── {ID_FACTURA_CODIFICADO}.xml
        └── ...
```

El nombre del archivo XML correspondiente a un registro de facturación se obtiene a partir del identificador de factura (`InvoiceID`) codificado en hexadecimal.

En los sistemas NO VERI*FACTU se utiliza una estructura equivalente para la información correspondiente a los registros de eventos.

Las cadenas de eventos se almacenan dentro de `EventChains`, separadas por emisor:

```text
EventChains
└── {NIF_EMISOR}
    ├── _{NIF_EMISOR}.csv
    ├── 202609.csv
    └── ...
```

Los registros de eventos se conservan individualmente en formato XML dentro de `Events`, utilizando igualmente la estructura **Emisor > Año**:

```text
Events
└── {NIF_EMISOR}
    └── 2026
        ├── 00000000000000000001.xml
        ├── 00000000000000000002.xml
        ├── 00000000000000000003.xml
        └── ...
```

En este caso, el nombre del archivo se corresponde con el identificador secuencial del eslabón dentro de la cadena de eventos (`EventChainLinkID`), representado con 20 posiciones.

### Conservación de la información

Los directorios `Blockchains`, `Invoices`, `EventChains` y `Events` contienen información relacionada entre sí y forman parte del estado persistente gestionado por la biblioteca.

En particular, en los sistemas NO VERI*FACTU los registros de facturación y de eventos son conservados localmente por el sistema, por lo que debe garantizarse su adecuada conservación e integridad.

Por este motivo, se recomienda incluir el directorio de trabajo de VeriFactu dentro de la política de copias de seguridad del sistema informático y evitar la manipulación manual de sus archivos.

La biblioteca se encarga automáticamente de crear y gestionar estos directorios y archivos, por lo que en condiciones normales no es necesario acceder directamente a ellos ni modificar su contenido.

<a name="messages"/>

## Operaciones envío

La capa de negocio de la aplicación utiliza el objeto `Invoice` para representar una factura, sobre la cual podemos realizar distintos tipos de operaciones. La clase `Invoice` contiene la información de una factura relacionada con las especificaciones de Verifactu (vendedor, comprador, número y fecha factura y detalle de bases imponibles, tipos y cuotas).
Las operaciones de alta y anulación de una factura en Verifactu toman como parámetro de entrada una instancia del objeto `Invoice`. Estas operaciones se representan con los objetos `InvoiceEntry` e `InvoiceCancellation` para los registros de alta y cancelación respectivamente.

```C#

// Creación de una instancia de Invoice
var invoice = new Invoice("GIT-EJ-0001", new DateTime(2024, 11, 17), "B12959755")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "IRENE SOLUTIONS SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

```


### Alta

Para crear y enviar un registro de alta, lo primero que debemos hacer es crear la instancia del objeto `Invoice` a enviar; para realizar el envío creamos una instancia del la clase `InvoiceEntry`, pasándole en el constructor como parámetro de entrada la instancia de `Invoice` a enviar.
Una vez creada nuestra instancia de `InvoiceEntry` podemos contabilizarla en la cadena de bloques del vendedor y enviarla utilizando el método `Save`.

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-0002", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

### Anulación

Para crear y enviar un registro de anulación de un alta previamente envíada, lo primero que debemos hacer es crear la instancia del objeto `Invoice` a enviar; para realizar el envío creamos una instancia del la clase `InvoiceCancellation`, pasándole en el constructor como parámetro de entrada la instancia de `Invoice` cuyo registro de anulación queremos enviar.
Una vez creada nuestra instancia de `InvoiceCancellation` podemos contabilizarla en la cadena de bloques del vendedor y enviarla utilizando el método `Save`.

```C#

// Creamos una instancia de la clase factura con los datos del documento a anular
var invoice = new Invoice("GIT-EJ-0002", new DateTime(2024, 11, 15), "B72877814")
{
    SellerName = "WEFINZ GANDIA SL",
};

// Creamos la cancelación de la factura
var invoiceCancellation = new InvoiceCancellation(invoice);

// Guardamos la cancelación factura
invoiceCancellation.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceCancellation.Response}");

```

<a name="batch"/>

## Operaciones envío lotes

Cuando tenemos varias facturas que enviar, utilizaremos el envío de lotes para ello como en el ejemplo siguiente.

```C#

var testId = "00";
int start = 0;

// Creo el lote de facturas
var invoiceBatch = new InvoiceBatch("B10795649");

// Añado 50 registros de alta
for (int i = 1; i < 50; i++)
{

    // Creamos una instancia de la clase factura
    var invoice = new Invoice($"TEST{testId}" + $"{start + i}".PadLeft(8, '0'), new DateTime(2025, 4, 24), invoiceBatch.SellerID)
    {
        InvoiceType = TipoFactura.F1,
        SellerName = "KIVU SOLUTIONS SL",
        BuyerID = "B44531218",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
        TaxItems = new List<TaxItem>() {
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 4,
                TaxBase = 10,
                TaxAmount = 0.4m
            },
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 21,
                TaxBase = 100,
                TaxAmount = 21
            }
        }
    };

    // Creamos el documento de alta
    Debug.Print($"Añadiendo factura {invoice} {DateTime.Now}");
    var invoiceEntry = new InvoiceEntry(invoice);

    // Añadimos el documentos al lote
    invoiceBatch.Add(invoiceEntry);

}

var results = invoiceBatch.Save(); // Guardamos el lote: Se contabiliza y envía a la AEAT

foreach (var result in results) 
    Debug.Print($"Resultado del envío de la factura {result.Value}: {result.Value.Status}");

```
<a name="blockchain"/>

## Operaciones cadena de bloques

> [!CAUTION]
> Por lo general la biblioteca se encarga de realizar las operaciones en la cadena de bloques por nosotros. Es importante señalar que el contenido del presente apartado no es necesario para el uso normal de la biblioteca, y que está redactado con la finalidad de documentar en profundidad el funcionamiento de la misma. Si no es un usuario avanzado no realice modificaciones sobre las cadenas de bloques o de lo contrario podría romper el encadenamiento.

Como indicábamos en la sección del sistema de archivos, la información de las cadenas de bloques de almacena en la carpeta Blockchains cuya ruta se encuentra en el archivo de configuración. La información se almacena en formato csv en archivos con la siguiente nomenclatura:

* _{NIF_EMISOR}.csv: Este archivo contiene la información del último eslabón de la cadena. Número de eslabón, fecha y hora de generación, huella, fecha factura, NIF emisor y número factura.
* {FechaGeneracion:yyyyMM}.csv: Contiene el bloque de la cadena correspondiente al año y mes de fecha generación correspondiente. Por lo tanto, la información de la cadena de bloques completa se obtendrá de la concatenación de todos estos archivos. Número de eslabón, fecha y hora generación, huella, fecha factura, NIF emisor y cadena de entrada utilizada para el cálculo del hash entre corchetes.
* {FechaGeneracion:yyyyMM}.PREV.csv: Copia de seguridad de la cadena de bloques antes de la inserción del último eslabón.


### Clase Blockchain

La clase Blockchain es la encargada de la gestión de la cadena de bloques de un emisor de facturas concreto. Únicamente puede existir una instancia de está clase por vendedor durante la ejecución del programa.
La forma de obtener la instancia de esta clase para un vendedor concreto es mediante el método Get de la clase:

```C#         

// Obtenemos el controlador de la cadena de bloques del vendedor Irene Solutions SL
// mediante el método Get, al cual le pasamos el NIF de Irene Solutions SL
var sellerBlockchain = Blockchain.Get("B12959755");

```

**Propiedades**

| Propiedad  | Descripción |
| -------------  | ------------- |
| BlockchainDataFileName  | Archivo que almacena una porción del Blockchain correspondiente a los movimientos de un mes. |
| BlockchainDataPreviousFileName  | Archivo copia de seguridad que almacena una porción del Blockchain correspondiente a los movimientos de un mes excepto el último movimiento. Es la copia del archivo con el nombre BlockchainDataFileName antes del registro del último movimiento. |
| BlockchainPath  | Path del directorio de archivado de los datos de la cadena. |
| BlockchainVarFileName  | Archivo que almacena el valor de las variables en curso de la cadena. |
| Current  | Último elemento de la cadena. |
| CurrentID  | Identificador del último eslabón de la cadena. |
| CurrentTimeStamp  | Momento de generación del último eslabón de la cadena. |
| Initialized  | Indica si el sistema de cadena de bloques está inicializado. |
| Key  | Identificador único de la instancia. Se hereda de SingletonByKey\<T\>.|
| Previous  | Penúltimo elemento de la cadena. |
| PreviousID  | Identificador del penúltimo eslabón de la cadena. |
| PreviousTimeStamp  | Momento de generación del penúltimo eslabón de la cadena. |
| SellerID  | Identificador del vendedor. Debe utilizarse el identificador fiscal si existe (NIF, VAT Number...). En caso de no existir, se puede utilizar el número DUNS o cualquier otro identificador acordado. |

**Métodos**

| Método  | Descripción |
| -------------  | ------------- |
| Add(List\<Registro\> )  | Añade una lista de elementos a la cadena de bloques. |
| Add(Registro)  | Añade un elemento a la cadena de bloques. |
| Delete  | Elimina el último elememto añadido a la cadena. |
| Get  | Devuelve la instancia correspondiente a la cadena de bloques de un emisor de facturas. |

**Ejemplo inicialización de la cadena de bloques de un vendedor**

```C#
          
// Creamos una instancia de la clase factura (primera factura)
var invoiceFirst = new Invoice("TEST001", new DateTime(2024, 10, 14), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registroFirst = invoiceFirst.GetRegistroAlta();

// Ahora obtenemos el controlador de la cadena de bloques del vendedor
var blockchain = Blockchain.Get(invoiceFirst.SellerID);

// Añadimos el registro de alta
blockchain.Add(registroFirst);

// Creamos una instancia de la clase factura (segunda factura)
var invoiceSecond = new Invoice("TEST002", new DateTime(2024, 10, 14), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registroSecond = invoiceSecond.GetRegistroAlta();

// Añadimos el registro de alta
blockchain.Add(registroSecond);

Debug.Print($"La huella de la primera factura es: {registroFirst.GetHashOutput()}");
Debug.Print($"La huella de la segunda factura es: {registroSecond.GetHashOutput()}");

```


### Contabilización de una factura 

El proceso de contabilización de una factura se realiza mediante el método Save de las clases `InvoiceEntry` o `InvoiceCancellation`. Este proceso realiza las siguientes operaciones:

1. Añade el registro de la factura a la cadena de bloques, lo cual actualiza su fecha de generación y su huella.
2. Obtiene el xml del registro y lo almacena en la carpeta de almacenamiento de registros establecida en la configuración.
3. Marca el objeto InvoiceEntry o InvoiceCancellation como contabilizado (Posted = true).
4. Realiza el envío a la AEAT y procesa la respuesta almacenándola también el el sistema de archivos.

### Contabilización de varias facturas

Este mecanismo se utiliza en las colas diseñadas para la gestión de flujo.

### Eliminación de facturas

Tanto los registros de alta como los de cancelación tienen la consideración de facturas para la biblioteca. Cuando un registro de alta es erróneo y ha sido transmitido a la AEAT, debemos realizar el envío de cancelación del mismo, lo cual no supone "eliminar" el registro de la cadena de bloques. En caso de que necesitara realizar una operación de este tipo, póngase en contacto con nosotros support@irenesolutions.com, para que podamos examinar el caso en profundidad en busca de la solución.

<a name="hash"/>

## Operaciones huella
<a name="qr"/>

Generalmente no deberemos preocuparnos por la gestión de la cadena de bloques, ya que el programa se encarga de realizar las operaciones necesarias. Si queremos realizar el cálculo del valor del hash para un registro de alta o anulación determinado, lo podemos hacer del siguiente modo:

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GITHUB-EJ-003", new DateTime(2024, 11, 4), "B72877814")
{
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registro = invoice.GetRegistroAlta();

// El registro no ha sido envíado, pero forzamos el valor de
// FechaHoraHusoGenRegistro para que coincida con el último envío a la AEAT
var fechaHoraHusoGenRegistro = new DateTime(2024, 11, 4, 12, 36, 39); //2024-01-01T19:20:30+01:00 en España peninsula
registro.FechaHoraHusoGenRegistro = XmlParser.GetXmlDateTimeIso8601(fechaHoraHusoGenRegistro);

// Establecemos el valor del encadenamiento anterior
registro.Encadenamiento = new Encadenamiento() 
{ 
    RegistroAnterior = new RegistroAnterior() 
    { 
        Huella = "8C8DCEFB120522E0C71BC19902F44D5334FF6C98E74F0E3AC1D1E5A30C2EA836" 
    } 
};

// Obtenemos el valor de la huella
var hash = registro.GetHashOutput(); // 4EECCE4DD48C0539665385D61D451BA921B7160CA6FEF46CD3C2E2BC5C778E14

```


## Operaciones código QR

### 1. Obtención de la «URL» de cotejo o remisión de información de la factura contenida en el código «QR»

En este ejemplo obtendremos la url para el servicio de validación de una factura envíada al entorno de pruebas de la AEAT.

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GITHUB-EJ-004", new DateTime(2024, 11, 4), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registro = invoice.GetRegistroAlta();

// Obtenemos la url
var urlValidacion = registro.GetUrlValidate(); //https://prewww2.aeat.es/wlpl/TIKE-CONT/ValidarQR?nif=B72877814&numserie=GITHUB-EJ-004&fecha=04-11-2024&importe=131.4

```

### 2. Obtención de Bitmap con el QR con la URL de cotejo o remisión de información de la factura

En este ejemplo obtendremos la imágen del QR de la url para el servicio de validación de una factura envíada previamente al entorno de pruebas de la AEAT:

![image](https://github.com/user-attachments/assets/bc0e7562-4f20-4acc-a17d-95434f7e8ab1)


```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GITHUB-EJ-004", new DateTime(2024, 11, 4), "B72877814")
{
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registro = invoice.GetRegistroAlta();

// Obtenemos la imágen del QR
var bmQr = registro.GetValidateQr();

File.WriteAllBytes(@"C:\Users\usuario\Downloads\ValidateQrSampe.bmp", bmQr);

```


<a name="fc"/>

## Control de flujo

La AEAT establece en sus especificaciones, que la aplicación debe disponer de un control de flujo que respete los tiempos de espera entre envíos. Estos tiempos vienen en las respuestas que remite. 
El sistema informático debe esperar antes de realizar otro envío a que transcurra este tiempo o se alcancen los 1.000 registros pendientes de envío. En el siguiente ejemplo veremos como podemos gestionar este flujo con Verifactu:

```C#
          
// En este ejemplo añadimos a la cola de envío de registros 1.005 registros de
// alta y 10 registros de cancelación (de los 10 primeros registros de alta)
// Si activamos el log podremos revisar en el mismo que el sistema realiza 2
// envíos. El primero al alcanzar los 1.000 resgistros, y el segundo al transcurrir
// el tiempo de espera establecido en la respuesta a la primera llamada.

// Activo el log
Settings.Current.LoggingEnabled = true;

var testId = "08";
int start = 0;

// Deshabilito la validación de NIF en linea con la AEAT
Settings.Current.SkipNifAeatValidation = true;
// Deshabilito la validación de NIFs intracomunitarios
Settings.Current.SkipViesVatNumberValidation = true;

// Añado 1.005 registros de alta
for (int i = 1; i < 1006; i++)
{

    // Creamos una instancia de la clase factura
    var invoice = new Invoice($"TEST{testId}" + $"{start + i}".PadLeft(8, '0'), new DateTime(2024, 10, 29), "B10795649")
    {
        InvoiceType = TipoFactura.F1,
        SellerName = "KIVU SOLUTIONS SL",
        BuyerID = "B44531218",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
        TaxItems = new List<TaxItem>() {
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 4,
                TaxBase = 10,
                TaxAmount = 0.4m
            },
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 21,
                TaxBase = 100,
                TaxAmount = 21
            }
        }
    };

    // Creamos el documento de alta
    Debug.Print($"Añadiendo factura {invoice} {DateTime.Now}");
    var invoiceEntry = new InvoiceEntry(invoice);

    // Añadimos el documentos a la cola de procesamiento:
    // En la cola se irán realizando los envíos cuando
    // los documentos en espera sean 1.000 o cuando el
    // tiempo de espera haya finalizado
    InvoiceQueue.ActiveInvoiceQueue.Add(invoiceEntry);

}

// Añado la cancelación de los primeros 10 registros
for (int i = 1; i < 11; i++)
{

    // Creamos una instancia de la clase factura
    var invoice = new Invoice($"TEST{testId}" + $"{start + i}".PadLeft(8, '0'), new DateTime(2024, 10, 29), "B10795649")
    {
        InvoiceType = TipoFactura.F1,
        SellerName = "KIVU SOLUTIONS SL",
        BuyerID = "B44531218",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
        TaxItems = new List<TaxItem>() {
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 4,
                TaxBase = 10,
                TaxAmount = 0.4m
            },
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 21,
                TaxBase = 100,
                TaxAmount = 21
            }
        }
    };

    // Creamos el documento de alta
    Debug.Print($"Añadiendo factura {invoice} {DateTime.Now}");
    var invoiceCencellation = new InvoiceCancellation(invoice);

    // Añadimos el documentos a la cola de procesamiento:
    // En la cola se irán realizando los envíos cuando
    // los documentos en espera sean 1.000 o cuando el
    // tiempo de espera haya finalizado
    InvoiceQueue.ActiveInvoiceQueue.Add(invoiceCencellation);

}
```

Al ejecutar este código, si tenemos el log activado obtendremos la siguiente información en el mismo:

```

[000001] 2024-11-15 17:31:48: Ejecutando por cola (B10795649) tras tiempo espera en segundos: 60 desde 01/01/0001 0:00:00 hasta 01/01/0001 0:01:00
[000002] 2024-11-15 17:31:48: Actualizando datos de la cadena de bloques (B10795649) en 1000 elementos 15/11/2024 17:31:48
[000003] 2024-11-15 17:31:49: Finalizada actualización de datos de la cadena de bloques en 1000 elementos 15/11/2024 17:31:49
[000004] 2024-11-15 17:31:49: Enviando datos a la AEAT B10795649 de 1000 elementos 15/11/2024 17:31:49
[000005] 2024-11-15 17:31:52: Finalizado envío de datos B10795649 a la AEAT de 1000 elementos (quedan 15 registros) 15/11/2024 17:31:52
[000006] 2024-11-15 17:31:52: Establecido momento próxima ejecución B10795649 (LastProcessMoment: 15/11/2024 17:31:52 + CurrentWaitSecods: 60) = 15/11/2024 17:32:52
[000007] 2024-11-15 17:32:53: Ejecutando por cola (B10795649) tras tiempo espera en segundos: 60 desde 15/11/2024 17:31:52 hasta 15/11/2024 17:32:52
[000008] 2024-11-15 17:32:53: Actualizando datos de la cadena de bloques (B10795649) en 15 elementos 15/11/2024 17:32:53
[000009] 2024-11-15 17:32:53: Finalizada actualización de datos de la cadena de bloques en 15 elementos 15/11/2024 17:32:53
[000010] 2024-11-15 17:32:53: Enviando datos a la AEAT B10795649 de 15 elementos 15/11/2024 17:32:53
[000011] 2024-11-15 17:32:53: Finalizado envío de datos B10795649 a la AEAT de 15 elementos (quedan 0 registros) 15/11/2024 17:32:53
[000012] 2024-11-15 17:32:53: Establecido momento próxima ejecución B10795649 (LastProcessMoment: 15/11/2024 17:32:53 + CurrentWaitSecods: 60) = 15/11/2024 17:33:53


```

> [!IMPORTANT]
> Es importante señalar que el control de flujo se desarrolla en un hilo diferente al principal. Es importante asegurarnos,
> antes de finalizar la ejecución de nuestra aplicación en el hilo principal, de que finalizamos el proceso de control
> de flujo.

El control de flujo se finaliza de la siguiente manera:

```C#

// Cerramos la cola asegurandonos previamente de que no queda nada pendiente
if (InvoiceQueue.ActiveInvoiceQueue.Count == 0)
    InvoiceQueue.Exit();

```

###  Tratamiento de los resultados en los envíos mediante la cola de control de flujo

En el control de flujo, el envío de los documentos se realiza de forma asíncrona, por lo que es necesario disponer de un mecanismo que nos permita tratar el resultado de un envío cuando este haya finalizado. Esta labor la podemos realizar asignando un valor a la propiedad estática `InvoiceQueue.SentFinished`; se trata de un delegado que nos permite asignar un procedimiento para el tratamiento del resultado de los envíos realizados. 
En el siguiente ejemplo vamos a asignar un procedimiento que hemos creado para tratar los resultados de los envíos, y posteriormente añadiremos dos facturas a la cola de envíos. Una vez se hayan enviado, veremos como nuestra función trata los resultados:

```C#

/// <summary>
/// Este procedimiento se utiliza pra recoger el resultado del envío de la cola
/// una vez finalizado el envío y tratar el resultado.
/// </summary>
/// <param name="invoiceActionList">Lista de acciones de factura.</param>
/// <param name="aeatResponse">Respuesta de la AEAT.</param>
private void CheckInvoices(List<InvoiceAction> invoiceActionList, RespuestaRegFactuSistemaFacturacion aeatResponse) 
{

    Debug.Print($"Respuesta de la AEAT: {aeatResponse}.");

    foreach (var invoiceAction in invoiceActionList) 
        Debug.Print($"Factura {invoiceAction} envíada con resultado: {invoiceAction.Status}.");
        
}

/// <summary>
/// Este procedimiento se utiliza pra recoger el error del envío de la cola
/// una vez finalizado el envío y tratar el resultado.
/// </summary>
/// <param name="invoiceActionList">Lista de acciones de factura.</param>
/// <param name="ex">Excepción que ha impedido obtener la respuesta de la AEAT.</param>
private void CheckError(List<InvoiceAction> invoiceActionList, Exception ex)
{

    Debug.Print($"Error al enviar a la AEAT: {ex.Message}.");

    foreach (var invoiceAction in invoiceActionList)
        Debug.Print($"Factura {invoiceAction} no ha sido envíada por el error: {ex.Message}.");

}

/// <summary>
/// Envía dos facturas a la cola de envío, una correcta y otra incorrecta.
/// </summary>
private void EjFlowControlWithCheckInvoices()
{

    // En este ejemplo añadimos a la cola una factura que dará error en el envío y otra correcta.

    // Activo el log
    Settings.Current.LoggingEnabled = true;

    var testId = "22";

    // Deshabilito la validación de NIF en linea con la AEAT
    Settings.Current.SkipNifAeatValidation = true;
    // Deshabilito la validación de NIFs intracomunitarios
    Settings.Current.SkipViesVatNumberValidation = true;

    // Añadimos manejador del evento SentFinished
    InvoiceQueue.SentFinished = CheckInvoices;

    // Añadimos manejador del evento SentError
    InvoiceQueue.SentError = CheckError;

    // Creamos una instancia de la clase factura INCORRECTA
    var invoiceKo = new Invoice($"TEST{testId}001-KO".PadLeft(8, '0'), new DateTime(2025, 2, 4), "B75484220")
    {
        InvoiceType = TipoFactura.F1,
        SellerName = "WEFINZ CASTELLON SL",
        BuyerID = "19006851L",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
        TaxItems = new List<TaxItem>() {
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 21,
                TaxBase = 1000,
                TaxAmount = 210
            }
        }
    };

    var invoiceEntryKo = new InvoiceEntry(invoiceKo);

    InvoiceQueue.ActiveInvoiceQueue.Add(invoiceEntryKo); // Añadimos factura INCORRECTA

    // Creamos una instancia de la clase factura CORRECTA
    var invoiceOk = new Invoice($"TEST{testId}002-OK".PadLeft(8, '0'), new DateTime(2025, 2, 4), "B75484220")
    {
        InvoiceType = TipoFactura.F1,
        SellerName = "WEFINZ CASTELLON SL",
        BuyerID = "B44531218",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
        TaxItems = new List<TaxItem>() {
                new TaxItem()
                {
                    TaxScheme = ClaveRegimen.RegimenGeneral,
                    TaxType = CalificacionOperacion.S1,
                    TaxRate = 21,
                    TaxBase = 1000,
                    TaxAmount = 210
                }
            }
    };

    var invoiceEntryOk = new InvoiceEntry(invoiceOk);

    InvoiceQueue.ActiveInvoiceQueue.Add(invoiceEntryOk); // Añadimos factura CORRECTA

    InvoiceQueue.Exit();

}

```
El procedimiento `CheckInvoices` se ocupa de tratar los resultados de los envíos. El procedimiento `EjFlowControlWithCheckInvoices` añade dos facturas a la cola para su envío.

<a name="vnf"/>

## Validación de NIF

```C#

var nifVal = new NifValidation("B12959755", "IRENE SOLUTIONS SL");
var errors = nifVal.GetErrors();       

```
<a name="vnfs"/>

## Validación de NIF por lotes

```C#

var errors = NifValidation.GetBatchErrors(new List<Contribuyente>()
    {
        new Contribuyente {Nif = "B12959755", Nombre = "IRENE SOLUTIONS SL" },
        new Contribuyente {Nif = "B44531218", Nombre = "WEFINZ SOLUTIONS SL" },
        new Contribuyente {Nif = "18006851Z", Nombre = "FULANITO SOTANO" },
        new Contribuyente {Nif = "52449287D", Nombre = "SOTANITO MENGANO" }
    }
);           

```
<a name="vue"/>

## Validación de números de IVA intracomunitarios

```C#

bool isValid = ViesVatNumber.Validate("ESB44531218");     

```

<a name="st"/>

## Trabajo con diferentes certificados por OT o configuraciones distintas

En ocasiones podemos tener la necesidad de trabajar con distintas opciones de configuración, por ejemplo, podemos tener dos empresas en nuestro sistema de facturación, y desearíamos trabajar en una de ellas en el entorno de pruebas y en la otra en el entorno de producción de la AEAT. Otro problema habitual puede ser el que no dispongamos de un certificado digital de colaborador social o empresa fabricante de software que autorizado a realizar envíos en nombre de varios obligados tributarios (OT).

> [!NOTE]  
> El certificado para las comunicaciones se puede gestionar directamente mediante la propiedad estática Certificate de la clase Wsd. Cambiar el valor de esta propiedad nos permite ir alternando certificados. También es importante señalar que si esta propiedad es nula, cada  vez que se realiza un envío el sistema carga el certificado establecido en la configuración. Sin embargo si el valor de Certificate está establecido, se utilizará este certificado para las comunicaciones, sin necesidad de realizar la carga para cada petición.

```C#
Wsd.Certificate = new X509Certificate2(@"C:\cert.p12", "12345", X509KeyStorageFlags.Exportable);

```

Una aproximación para resolver este tipo de situaciones es la de utilizar un archivo de configuración distinto por cada obligado tributario (OT), e ir cargando la configuración de trabajo del sistema según trabajemos con uno u otro.

> [!CAUTION]
> Es importante asegurarse que la cola de envíos está vacía, si nuestra aplicación hace uso de la funcionalidad de control de flujo.

En el ejemplo siguiente se muestra como se guardan distintos archivos de configuración, y como se establece el uso de uno u otro en la aplicación. Cada vez que se realiza un envío a la AEAT, se carga el certificado establecido en la configuración en ese momento, de modo que cambiando de archivo de configuración podemos (entre otras cosas) cambiar el certificado con el que se va a realizar el envío.

### C#
```C#

// Trabajos con varios obligados tributarios (OT) utilizando distintos certificados:
// Para trabajar con un certificado digital para distintos tributarios necesitaremos
// disponer de un archivo de configuración distinto para cada uno.
// Posteriormente, en el entorno de ejecución, le diremos a la aplicación con qué
// archivo de configuración queremos trabajar.

// IMPORTANTE !!!!!
// La cola de envíos debe estar vacía antes de cambiar de OT si se van a utilizar
// distintos certificados o configuraciónes del sistema diferentes.
            
if (InvoiceQueue.ActiveInvoiceQueue.Count > 0)
    return; // Si la cola no está vacía cancelamos

// En el ejemplo vamos a crear dos archivos de configuración distintos para dos 
// obligados tributarios B12959755 IRENE SOLUTIONS SL y B44531218 WEFINZ SOLUTIONS SL

// 1. Creamos los archivos de configuración, incluyendo en cada uno el certificado
// correspondiente al OT

Settings.SetConfigFileName("B12959755.xml"); // Establecemos el nombre del archivo de configuración
Settings.Current.CertificatePath = @"C:\Certificado_B12959755.pfx";
Settings.Current.CertificatePassword = "password certificado 1";
Settings.Save(); // Guardamos el archivo de configuraciíon 1

Settings.SetConfigFileName("B44531218.xml"); // Establecemos el nombre del archivo de configuración
Settings.Current.CertificatePath = @"C:\Certificado_B44531218.p12";
Settings.Current.CertificatePassword = "password certificado 2";
Settings.Save(); // Guardamos el archivo de configuraciíon 2

// Cuando queramos trabajar con la configuración 1
Settings.SetConfigFileName("B12959755.xml");

// Cuando queramos trabajar con la configuración 2
Settings.SetConfigFileName("B44531218.xml");

```

### VB
```VB

' Trabajos con varios obligados tributarios (OT) utilizando distintos certificados
' Para trabajar con un certificado digital para distintos tributarios necesitaremos
' disponer de un archivo de configuración distinto para cada uno.
' Posteriormente, en el entorno de ejecución, le diremos a la aplicación con qué
' archivo de configuración queremos trabajar.

' IMPORTANTE !!!!!
' La cola de envíos debe estar vacía antes de cambiar de OT si se van a utilizar
' distintos certificados o configuraciónes del sistema diferentes.

If (InvoiceQueue.ActiveInvoiceQueue.Count > 0) Then
    Exit Sub ' Si la cola no está vacía cancelamos
End If

' En el ejemplo vamos a crear dos archivos de configuración distintos para dos 
' obligados tributarios B12959755 IRENE SOLUTIONS SL y B44531218 WEFINZ SOLUTIONS SL

' 1. Creamos los archivos de configuración, incluyendo en cada uno el certificado
' correspondiente al OT

Settings.SetConfigFileName("B12959755.xml") ' Establecemos el nombre del archivo de configuración
Settings.Current.CertificatePath = @"C:\Certificado_B12959755.pfx"
Settings.Current.CertificatePassword = "password certificado 1"
Settings.Save() ' Guardamos el archivo de configuraciíon 1

Settings.SetConfigFileName("B44531218.xml") ' Establecemos el nombre del archivo de configuración
Settings.Current.CertificatePath = @"C:\Certificado_B44531218.p12"
Settings.Current.CertificatePassword = "password certificado 2"
Settings.Save(); ' Guardamos el archivo de configuraciíon 2

' Cuando queramos trabajar con la configuración 1
Settings.SetConfigFileName("B12959755.xml")

' Cuando queramos trabajar con la configuración 2
Settings.SetConfigFileName("B44531218.xml")

```


<a name="api"/>

## API REST

La funcionalidad de la biblioteca Verifactu está disponible en línea mediante un API REST. El uso del API REST elimina la necesidad de preocuparse de los certificados digitales, del almacenamiento de las cadenas de bloques y de los documentos xml; Ya que todas estas funciones se realizan en la nube.
Los Endpoints disponibles son:

1. Envío registros alta: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/Create 
2. Envío registro anulación: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/Cancel
3. Generación de código QR: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/GetQrCode
4. Consulta de emisores: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/GetSellers
5. Consulta de envíos realizados: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/GetFilteredList
6. Consulta registros AEAT: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/GetAeatInvoices
7. Envío de lote facturas: https://facturae.irenesolutions.com:8050/Kivu/Taxes/Verifactu/Invoices/CreateBatch

La clase `ApiClient` del espacio de nombres VeriFactu.Net.Rest encapsula las llamadas al API REST para que se puedan realizar desde el propio software. 

>[!IMPORTANT]  
> Es importante antes de utilizar esta clase que hayamos obtenido nuestra `ServiceKey` accediendo a este [enlace](https://facturae.irenesolutions.com/verifactu/go). Una vez tengamos nuestra `ServiceKey` debemos guardarla en la configuración editando nuestro archivo Settings.xml o mediante programación.

```C#

// Guardar ServiceKey
Settings.Current.Api.ServiceKey = "My_ServiceKey";
Settings.Save();

```

### Envío de un registro de alta mediante el API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-00039", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 4,
            TaxBase = 1000,
            TaxAmount = 40m
        },
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0) 
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

} 
else 
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}    


```

### Envío de un registro de anulación mediante el API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-00039", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL"               
};

dynamic result = ApiClient.Delete(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento anulado con CSV: {csv}");
    else
        Debug.Print($"El envío de anulación no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```

### Envío de un registro de **subsanación** mediante el API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-TEST20250403-003", new DateTime(2025, 1, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxRate = 21,
            TaxBase = 2000,
            TaxAmount = 420
        }
    }
};

dynamic result = ApiClient.CreateFix(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```

### Envío de un registro de **subsanación con rechazo previo de la AEAT** mediante el API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-TEST20250403-00358", new DateTime(2025, 7, 22), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxRate = 21,
            TaxBase = 2000,
            TaxAmount = 420
        }
    }
};

dynamic result = ApiClient.CreateFixRejected(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```


### Obtención del código QR mediante el API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-00039", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 4,
            TaxBase = 1000,
            TaxAmount = 40m
        },
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

dynamic result = ApiClient.GetQr(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var bitMapBytes = Convert.FromBase64String(result.Return);
    Bitmap bm = new Bitmap(new MemoryStream(bitMapBytes));

}

```

### Consulta de los emisores de factura mediante el API REST

```C#

dynamic result = ApiClient.GetSellers();

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    foreach (var seller in result.Return)
        Debug.Print($"{seller.SellerID}: {seller.CompanyName}");

}

```

### Ejemplo factura simplificada API REST

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("FEJ060", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F2,
    SellerName = "WEFINZ GANDIA SL",
    Text = "PRESTACION SERVICIOS CLIENTES VARIOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```

### Ejemplo factura recargo equivalencia API REST

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("FEJ062", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS CLIENTES VARIOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RecEquivPeqEmp,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210,
            TaxRateSurcharge = 5.2m,
            TaxAmountSurcharge = 52
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}


```

### Ejemplo factura rectificativa API REST

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("FEJAB065", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.R1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS CLIENTES VARIOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = -100,
            TaxAmount = -21,
        }
    },
    RectificationItems = new List<RectificationItem>() 
    { 
        new RectificationItem()
        { 
            InvoiceID = "FEJ062",
            InvoiceDate = new DateTime(2024, 11, 15)
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```
### Ejemplo factura rectificativa *por sustitución* API REST

```C#

    // Creamos una instancia de la clase factura
    var invoice = new Invoice("FEJAB06587", new DateTime(2025, 7, 9), "B72877814")
    {
        InvoiceType = TipoFactura.R1,
        RectificationType = TipoRectificativa.S,
        SellerName = "WEFINZ GANDIA SL",
        BuyerID = "B44531218",
        BuyerName = "WEFINZ SOLUTIONS SL",
        Text = "RECTIFICATIVA POR SUSTITUCION ERROR PRECIO FACTURA",
        RectificationTaxBase = 2000,
        RectificationTaxAmount = 420,
        TaxItems = new List<TaxItem>() {
            new TaxItem()
            {
                TaxScheme = ClaveRegimen.RegimenGeneral,
                TaxType = CalificacionOperacion.S1,
                TaxRate = 21,
                TaxBase = 1000,
                TaxAmount = 210,
            }
        },
        RectificationItems = new List<RectificationItem>()
        {
            new RectificationItem()
            {
                InvoiceID = "FEJ062",
                InvoiceDate = new DateTime(2025, 7, 7)
            }
        }
    };

    dynamic result = ApiClient.Create(invoice);

    if (result.ResultCode != 0)
    {

        Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

    }
    else
    {

        var csv = $"{result.Return.CSV}";

        if (!string.IsNullOrEmpty(csv))
            Debug.Print($"Documento envíado con CSV: {csv}");
        else
            Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

    }

```

### Factura a la Administración con IVA diferido API REST

Este tipo de facturas se emiten a organismos públicos y es obligatorio informar de la fecha de operación.

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-086", new DateTime(2025, 03, 12), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "P1203200I",
    BuyerName = "AYUNTAMIENTO DE BURRIANA",
    Text = "CONSTRUCCION NUEVAS OFICINAS",
    OperationDate = new DateTime(2025, 03, 15), // Fecha operación obligatoria
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.ObraPteDevengoAdmonPublica,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```
### Factura con IVA no sujeto API REST

Operación no sujeta por artículo 7 LIVA (transmisiones de patrimonio empresarial...).

```C#
// Creamos una instacia de la clase factura
var invoice = new Invoice("FEJ002-NS-99", new DateTime(2025, 11, 12), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "OPERACION NO SUJETA ART 7 LIVA",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxType = CalificacionOperacion.N1,
            TaxBase = 1000,
        }
    }
};

dynamic result = ApiClient.Create(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    var csv = $"{result.Return.CSV}";

    if (!string.IsNullOrEmpty(csv))
        Debug.Print($"Documento envíado con CSV: {csv}");
    else
        Debug.Print($"El envío no se ha realizado con éxito: {result.Return.ErrorDescription}");

}

```

### Validación de un NIF API REST

Ejemplo de validación previa a envío de un NIF en la AEAT. Es conveniente realizar esta validación, sobre todo cuando el comprador es una persona física.

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("", new DateTime(1, 1, 1), "")
{
    BuyerID = "B12959755", // NIF a validar
    BuyerName = "IRENE SOLUTIONS SL", // Nombre a validar
};

dynamic result = ApiClient.ValidateNIF(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Error en el NIF: {result.ResultMessage}");

}
else
{
             
    Debug.Print($"NIF válido");

}


```

### Validación lote NIFs API REST

Ejemplo de validación previa a envío de un lote de NIFs en la AEAT. Es conveniente realizar esta validación, sobre todo cuando el comprador es una persona física.

```C#

// Factura con datos del contribuyente 1 a validar
var invoice1 = new Invoice("", new DateTime(1, 1, 1), "")
{
    BuyerID = "B12959755", // NIF a validar
    BuyerName = "IRENE SOLUTIONS SL", // Nombre a validar
};

// Factura con datos del contribuyente 2 a validar
var invoice2 = new Invoice("", new DateTime(1, 1, 1), "")
{
    BuyerID = "B44521318", // NIF a validar
    BuyerName = "WEFINZ SOLUTIONS SL", // Nombre a validar
};

var batch = new InvoicesBatch();
batch.Invoices = new List<Invoice>() { invoice1, invoice2 };

dynamic result = ApiClient.ValidateNIFs(batch);

if (result.ResultCode != 0)
{

    if (result.ResultCode != 9999)
    {

        Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

    }
    else
    {

        foreach (var ret in result.Return)
            Debug.Print($"El NIF {ret.Key} no es válido: {ret.Value}");

    }               

}
else 
{

    Debug.Print($"Validación realizada sin errores.");

} 

```
### Validación número de IVA intracomunitario API REST

Ejemplo de validación previa a envío de un número de IVA en el censo VIES. 

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("", new DateTime(1, 1, 1), "")
{
    BuyerID = "ESB12959755", // NIF a validar
    BuyerName = "IRENE SOLUTIONS SL", // Nombre a validar
};

dynamic result = ApiClient.ValidateViesVatNumber(invoice);

if (result.ResultCode != 0)
{

    Debug.Print($"Error en el NIF: {result.ResultMessage}"); 

}
else
{

    Debug.Print($"Número de IVA intracomunitario válido.");

}


```

### Consulta de facturas recibidas en la AEAT API REST

En el ejemplo siguiente realizamos una consulta de la facturas **recibidas** en VERI*FACTU de la AEAT por el OT con NIF B12959755 con nombre IRENE SOLUTIONS SL.

```C#


// Creamos una instancia de la clase factura
var invoice = new Invoice("", new DateTime(2024, 12, 1), "")
{
    BuyerID = "B12959755",
    BuyerName = "IRENE SOLUTIONS SL", 
};

dynamic result = ApiClient.GetAeatInvoices(invoice);

if (result.ResultCode == 0)
{

    foreach (var purchase in result.Return)
        Debug.Print($"Recuperada factura de {purchase.SellerID} número {purchase.InvoiceID}.");

}
else
{

    Debug.Print($"Error recuperando datos de la AEAT: {result.ResultMessage}");

}

```
### Consulta de facturas emitidas en la AEAT API REST

En el ejemplo siguiente realizamos una consulta de la facturas **emitidas** en VERI*FACTU de la AEAT por el OT con NIF B12959755 con nombre IRENE SOLUTIONS SL.

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("", new DateTime(2024, 12, 1), "B12959755")
{
    SellerName = "IRENE SOLUTIONS SL",
};

dynamic result = ApiClient.GetAeatInvoices(invoice);

if (result.ResultCode == 0)
{

    foreach (var sale in result.Return)
        Debug.Print($"Recuperada factura de {sale.SellerID} número {sale.InvoiceID}.");

}
else
{

    Debug.Print($"Error recuperando datos de la AEAT: {result.ResultMessage}");

}

```
### Consulta de envíos realizados API REST

Mediante esta funcionalidad podemos consultar todos los envíos que hemos realizado al API REST.

```C#

// Creamos una instancia de la clase filtro
var filterSet = new FilterSet()
{
    Offset = 0,
    Count = -1,
    Filters = new List<Filter>()
    {
        new Filter()
        {
            FieldName = "SellerID",
            Operator = "LIKE",
            Value = "'B12959755'"
        },
        new Filter()
        {
            FieldName = "InvoiceDate",
            Operator = "LIKE",
            Value = "'2025-%'"
        }
    }
};

dynamic result = ApiClient.GetFilteredList(filterSet);

if (result.ResultCode == 0)
{

    foreach (var invoice in result.Items)
        Debug.Print($"Recuperada factura de {invoice.SellerID} número {invoice.InvoiceID}.");

}
else
{

    Debug.Print($"Error recuperando datos: {result.ResultMessage}");

}

```
### Envío lote facturas API REST

En el ejemplo siguiente enviamos un lote de dos facturas.

```C#

// Creamos una instancia de la clase factura
var invoice1 = new Invoice("GIT-EJ-TEST20250403-003-001", new DateTime(2025, 1, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

var invoice2 = new Invoice("GIT-EJ-TEST20250403-003-002", new DateTime(2025, 1, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210
        }
    }
};

var batch = new InvoicesBatch();
batch.Invoices = new List<Invoice>() { invoice1, invoice2 };


dynamic result = ApiClient.CreateBatch(batch);

if (result.ResultCode != 0)
{

    Debug.Print($"Se ha producido un error al llamar al API: {result.ResultMessage}");

}
else
{

    foreach (var invoice in result.Return)
        Debug.Print($"Factura {invoice.InvoiceID} envíada con resultado {invoice.StatusResponse}.");

}

```


<a name="sampentr"/>

## Ejemplos altas

<a name="sampentrgral"/>

### Factura normal régimen general

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-0002", new DateTime(2024, 11, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```
<a name="sampentrsimp"/>

### Factura simplificada

La factura simplificada es el TIPO F2, y no es necesario informar datos del comprador.

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-F2-0050", new DateTime(2024, 12, 4), "B72877814")
{
    InvoiceType = TipoFactura.F2,
    SellerName = "WEFINZ GANDIA SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrrec"/>

### Factura recargo de equivalencia

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-022", new DateTime(2024, 10, 14), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "VENTA A COMERCIO MINORISTA",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RecEquivPeqEmp,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210m,
            TaxRateSurcharge = 5.2m, // Tipo recargo equivalencia
            TaxAmountSurcharge = 52m // Cuota recargo equivalencia
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");


```

<a name="sampentrrect"/>

### Factura rectificativa

Enviamos una factura normal y luego su rectificación. La capa de negocio crea las rectificativas por diferencias por defecto.

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-0076", new DateTime(2024, 12, 4), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 200,
            TaxAmount = 42
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();
   
// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

// Creamos una instancia de la clase factura para la factura rectificativa
var invoiceRectif = new Invoice("GIT-AB-0076", new DateTime(2024, 12, 10), "B72877814")
{
    InvoiceType = TipoFactura.R1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "ABONO ERROR PRECIO FACTURA GIT-EJ-0065",
    TaxItems = new List<TaxItem>() 
    {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = -100,
            TaxAmount = -21
        }
    },
    RectificationItems = new List<RectificationItem>() 
    { 
        new RectificationItem()
        { 
            InvoiceID = "GIT-EJ-0076",
            InvoiceDate = new DateTime(2024, 12, 4)
        }
    }
};

// Creamos la entrada de la factura rectificativa
var invoiceEntryRectif = new InvoiceEntry(invoiceRectif);
          
// Guardamos la factura rectificativa envíandola a la AEAT
invoiceEntryRectif.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntryRectif.Response}");

```

<a name="sampentrrectsust"/>

### Factura rectificativa sustitutiva

Ejemplo de creación de una factura rectificativa sustitutiva.

```csharp 

// Creamos una instancia de la clase factura para la factura rectificativa
var invoiceRectif = new Invoice("GIT-AB-008590", new DateTime(2025, 3, 12), "B72877814")
{
    InvoiceType = TipoFactura.R1,
    RectificationType = TipoRectificativa.S,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "ABONO ERROR PRECIO FACTURA",
    RectificationTaxBase = 200,
    RectificationTaxAmount = 42,
    TaxItems = new List<TaxItem>()
    {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    },
    RectificationItems = new List<RectificationItem>()
    {
        new RectificationItem()
        {
            InvoiceID = "GIT-EJ-00651",
            InvoiceDate = new DateTime(2025, 3, 12)
        }
    }
};

// Creamos la entrada de la factura rectificativa
var invoiceEntryRectif = new InvoiceEntry(invoiceRectif);          

// Guardamos la factura rectificativa envíandola a la AEAT
invoiceEntryRectif.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntryRectif.Response}");


```

<a name="sampentradmondif"/>

### Factura a la Administración con IVA diferido

Este tipo de facturas se emiten a organismos públicos y es obligatorio informar de la fecha de operación.

```csharp 

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-081", new DateTime(2024, 10, 10), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "P1203200I",
    BuyerName = "AYUNTAMIENTO DE BURRIANA",
    Text = "CONSTRUCCION NUEVAS OFICINAS",
    OperationDate = new DateTime(2024, 12, 10), // Fecha operación obligatoria
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.ObraPteDevengoAdmonPublica,
            TaxType = CalificacionOperacion.S1,
            TaxRate = 21,
            TaxBase = 1000,
            TaxAmount = 210m,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrnsart714"/>

### Factura operación No Sujeta artículo 7, 14, otros

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-094", new DateTime(2024, 10, 14), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "123456789",
    BuyerName = "CLIENTE EXTRANJERO SERVICIOS INFORMATICOS",
    BuyerIDType = IDType.PASAPORTE,
    BuyerCountryID = "US",
    Text = "SERVICIOS INFORMATICOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            Tax = Impuesto.OTROS,
            TaxType = CalificacionOperacion.N1,
            TaxBase = 1000,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrnsloc"/>

### Factura operación No Sujeta por Reglas de localización

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-095", new DateTime(2024, 10, 14), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "123456789",
    BuyerName = "CLIENTE EXTRANJERO SERVICIOS INFORMATICOS",
    BuyerIDType = IDType.PASAPORTE,
    BuyerCountryID = "US",
    Text = "CLIENTE EXTRANJERO SERVICIOS INFORMATICOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            Tax = Impuesto.OTROS,
            TaxType = CalificacionOperacion.N2,
            TaxBase = 1000,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrnssuplidos"/>

### Factura con Suplidos

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("TS08-001-095", new DateTime(2025, 1, 16), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B12959755",
    BuyerName = "IRENE SOLUTIONS SL",
    Text = "FACTURA CON SUPLIDOS",
    TaxItems = new List<TaxItem>() 
    {
        // Línea sujeta tipo IVA normal
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 650,
            TaxAmount = 136.50m
        },
        // Línea de suplidos
        new TaxItem()
        {
            Tax = Impuesto.OTROS,
            TaxType = CalificacionOperacion.N1,
            TaxBase = 100,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrex20"/>

### Factura exenta articulo 20 LIVA (Exenciones en operaciones interiores)

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-0002", new DateTime(2024, 12, 11), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "C# PROGRAMMING COURSE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxException = CausaExencion.E1,
            TaxBase = 200,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```
<a name="sampentrex25"/>

### Factura exenta articulo 25 LIVA (Entrega intracomunitaria)

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-001180", new DateTime(2025, 2, 7), "B12959755")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "IRENE SOLUTIONS SL",
    BuyerID = "IE3668997OH",
    BuyerName = "GOOGLE CLOUD EMEA LIMITED",
    BuyerCountryID = "IE",
    BuyerIDType = IDType.NIF_IVA,
    Text = "ENTREGA INTRACOMUNITARIA: COMPONENTES HARDWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxException = CausaExencion.E5,
            TaxBase = 200,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrtxidue"/>

### Factura a cliente con VAT number de la UE

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-00001", new DateTime(2025, 1, 9), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "IE3668997OH",
    BuyerName = "GOOGLE CLOUD EMEA LIMITED",
    BuyerIDType = IDType.NIF_IVA,
    BuyerCountryID = "IE",
    Text = "SERVICIOS INFORMATICOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxException = CausaExencion.E5,
            TaxBase = 100
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrtxidpassport"/>

### Factura a cliente con pasaporte como identificador

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-00002", new DateTime(2025, 1, 9), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "P4366918",
    BuyerName = "ESTIVE SOTANO MENGANO",
    BuyerIDType = IDType.PASAPORTE,
    BuyerCountryID = "ES",
    Text = "SERVICIOS INFORMATICOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");


```
<a name="sampentrtxidother"/>

### Factura a cliente otro documento probatorio como identificador

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-00004", new DateTime(2025, 1, 9), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "999",
    BuyerName = "ESTIVE SOTANO MENGANO",
    BuyerIDType = IDType.OTRO_DOC_PROBATORIO,
    BuyerCountryID = "US",
    Text = "SERVICIOS INFORMATICOS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrigic"/>

### Factura IGIC Canarias

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-0095", new DateTime(2024, 12, 4), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenGeneral,
            Tax = Impuesto.IGIC,
            TaxRate = 7,
            TaxBase = 100,
            TaxAmount = 7
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");


```

<a name="sampentrrebu"/>

### Factura REBU (Régimen especial de los bienes usados, objetos de arte, antigüedades y objetos de colección)

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-00809", new DateTime(2025, 2, 27), "B12959755")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "IRENE SOLUTIONS SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "VENTA SMARTPHONE REACONDICIONADO",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.Rebu,
            TaxBase = 1000m,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

}

```

<a name="sampentrexport"/>

### Factura Exportación

```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-EX-0003", new DateTime(2025, 7, 19), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "999",
    BuyerName = "US CUSTOMER",
    BuyerIDType = IDType.OTRO_DOC_PROBATORIO,
    BuyerCountryID = "US",
    Text = "DELL POWEREDGE R640 SERVER",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.Exportacion,
            TaxException = CausaExencion.E2,
            TaxBase = 1200,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");


```
<a name="sampentrexportcan"/>

### Factura Exportación (Canarias)

En el siguiente ejemplo vemos una entrega de bienes a un cliente con sede en Canarias por parte de una empresa con sede en la Península. El incoterm pactado en la operación es CIF, por lo que el vendedor se ocupa del transporte de las mercancías hasta un puerto de Canarias.

La entrega está sujeta en el territorio de aplicación del IVA español pero exenta por ser una exportación, sin perjuicio de su sujeción al IGIC en Canarias de acuerdo con la Ley 20/1991 o al IPSI en Ceuta y Melilla según la Ley 8/1991.

El exportador deberá presentar en la Aduana española la Declaración aduanera. Para ello, deberá disponer de un número de registro e identificación de los operadores económicos (número EORI) asignado por la autoridad aduanera.

Asimismo, debe declarar la base imponible del impuesto en la casilla 60 del modelo 303.

La factura emitida no lleva IVA. Deberá incluir una referencia al artículo 21 de la Ley 37/1992 y/o indicar que la operación está exenta (art. 6.1.j) del Real Decreto 1619/2012, de 30 de noviembre).





```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-EX-0003-CIF-CAN", new DateTime(2025, 7, 25), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B12959755",
    BuyerName = "IRENE SOLUTIONS SL",
    Text = "DELL POWEREDGE R640 SERVER",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.Exportacion,
            TaxException = CausaExencion.E2,
            TaxBase = 1200,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```

<a name="sampentrdda"/>

### Factura Entrega de Bienes Depósito Distinto del Aduanero (DDA)

En el siguiente ejemplo vemos una entrega de bienes realizada a un Depósito Distinto del Aduanero (DDA).

El régimen de Depósito Distinto del Aduanero (DDA) no es una operación "no sujeta" en sí misma, sino un régimen suspensivo del IVA que permite diferir el devengo y la exigibilidad del impuesto. Las operaciones que se realizan bajo este régimen están exentas o con suspensión del devengo del IVA hasta que los bienes salen del depósito y se ponen a disposición del adquirente final.

Los artículos relevantes para el DDA son:

Artículo 24. Exenciones en las importaciones de bienes. El Artículo 24.Uno.1º.e) de la LIVA establece la exención de las entregas de bienes destinados a ser vinculados a un régimen de depósito distinto del aduanero y de los que estén vinculados a dicho régimen.

Artículo 65. Entregas de bienes y prestaciones de servicios en régimen de depósito distinto del aduanero. Este artículo es fundamental, ya que regula las operaciones que pueden realizarse en el DDA con exención del IVA o suspensión del devengo:

Las entregas de bienes y prestaciones de servicios que se realicen mientras los bienes estén bajo el régimen DDA están exentas de IVA para el vendedor.

La exigibilidad del IVA se produce en el momento de la salida de los bienes del depósito (en el caso de importaciones, la "importación asimilada" a la importación, o en el caso de entregas intracomunitarias, la adquisición intracomunitaria).


```C#
// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-EX-0003-DDA", new DateTime(2025, 7, 25), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B12959755",
    BuyerName = "IRENE SOLUTIONS SL",
    Text = "DELL POWEREDGE R640 SERVER",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.Exportacion,
            TaxException = CausaExencion.E4,
            TaxBase = 1200,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");
```

<a name="sampentrreagyp"/>

### Factura emitida REAGYP

Cuando el destinatario de las facturas de operaciones englobadas en el régimen especial de la agricultura, ganadería y pesca; emite los recibos de las compensaciones agrarias.

```C#

// Creamos una instacia de la clase factura
var invoice = new Invoice("GIT-EJ-008010", new DateTime(2025, 8, 25), "B12959755")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "IRENE SOLUTIONS SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "OPERACION EN REAGYP",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxScheme = ClaveRegimen.RegimenEspecialAgriculturaArt25Ley19_1994, // REAGYP
            TaxBase = 100m,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Establecemos los valores que indican que la factura está emitida por el destinatario
var registroAlta = invoiceEntry.Registro as RegistroAlta;
            
registroAlta.EmitidaPorTerceroODestinatario = EmitidaPorTerceroODestinatario.D;
registroAlta.EmitidaPorTerceroODestinatarioSpecified = true;

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```
<a name="sampentrisp"/>

## Factura emitida Inversión del Sujeto Pasivo

Ejemplo de factura emitida con inversión del sujeto pasivo. Incluimos únicamente la base imponible indicando que la calificación operación de la línea de detalle es 'S2'.

```C#
// Creamos una instacia de la clase factura
var invoice = new Invoice("GIT-EJ-00284069", new DateTime(2025, 10, 6), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "VENTA DE CHATARRA",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxType = CalificacionOperacion.S2,
            TaxBase = 1000,
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");


```
<a name="sampentross"/>

## Factura emitida regímenes previstos en el Capítulo XI del Título IX (OSS e IOSS)

Vemos el ejemplo de una venta online, a un cliente particular portugués, de bienes por 200 euros. Se incluye la cuota de IVA portugués al 23% de 46 euros que posteriormente se declarará en el modelo 369 y será ingresada en Portugal por la AEAT.
En VERI*FACTU no se tiene en cuenta este importe ya que se trata de una operación no sujeta al IVA en España.

```C#
// Ejemplo venta online a particular portugués de bienes por 200 euros.
// Se incluye la cuota de IVA portugués al 23% de 46 euros que posteriormente
// se declarará en el modelo 369 y será ingresada en Portugal por la AEAT.
// En VERI*FACTU no se tiene en cuenta este importe ya que se trata de una
// operación no sujeta al IVA en España.

// Creamos una instacia de la clase factura
var invoice = new Invoice("GIT-EJ-251017-0003", new DateTime(2025, 10, 17), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "99999",
    BuyerName = "CLIENTE PARTICULAR PORTUGUES",
    BuyerCountryID = "PT",
    BuyerIDType = IDType.OTRO_DOC_PROBATORIO,
    Text = "VENTAS TIENDA ONLINE EN PORTUGAL",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxType = CalificacionOperacion.N2,
            TaxScheme = ClaveRegimen.IossRegEspMin,
            TaxBase = 200
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntry = new InvoiceEntry(invoice);

// Guardamos la factura
invoiceEntry.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Status}");

if (invoiceEntry.Status == "Correcto")
{

    // Consultamos el CSV
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.CSV}");

}
else
{

    // Consultamos el error
    Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.ErrorCode}: {invoiceEntry.ErrorDescription}");

}

// Consultamos el resultado devuelto por la AEAT
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntry.Response}");

```
<a name="sampentrf3"/>

## Factura emitida en sustitución de factura simplificada

En este ejemplo primero enviamos una factura simplificada y luego una F3 en sustitución de la misma.

```C#
// Creamos una instacia de la clase factura: F2 factura simplificada
var invoiceF2 = new Invoice("TICKET-EJ-F2-251017-003", new DateTime(2025, 10, 17), "B72877814")
{
    InvoiceType = TipoFactura.F2,
    SellerName = "WEFINZ GANDIA SL",
    Text = "CONSUMICIONES VARIAS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 10,
            TaxBase = 100,
            TaxAmount = 10
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntryF2 = new InvoiceEntry(invoiceF2);

// Guardamos la factura
invoiceEntryF2.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntryF2.Status}");

// Creamos una instacia de la clase factura: F3
var invoiceF3 = new Invoice("FACTURA-EJ-F2-251017-003", new DateTime(2025, 10, 17), "B72877814")
{
    InvoiceType = TipoFactura.F3,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B12959755",
    BuyerName = "IRENE SOLUTIONS SL",
    Text = "CONSUMICIONES VARIAS",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 10,
            TaxBase = 100,
            TaxAmount = 10
        }
    },
    RectificationItems = new List<RectificationItem>() 
    { 
        new RectificationItem()
        { 
            InvoiceID = "TICKET-EJ-F2-251017-001",
            InvoiceDate = new DateTime(2025, 10, 17)
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntryF3 = new InvoiceEntry(invoiceF3);

// Guardamos la factura
invoiceEntryF3.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntryF2.Status}");


```

<a name="comiterop"/>

## Interoperabilidad COM

Podemos hacer uso de la Interoperabilidad COM con objeto de utilizar la funcionalidad de Verifactu en Visual Basic 6, php, Microsoft Excel, Ms Office con VBA...
Si compilamos el proyecto `VeriFactu.Com.Interop.csproj` para la plataforma de destino que necesitemos, podremos hacer uso de la Iteroperabilidad COM de Microsoft para utilizar las funcionalidades de Verifactu.
En el ejemplo siguiente vamos a ver como utilizar la librería dll generada en Excel, haciendo uso de VBA (Visual Basic para Aplicaciones).

### Determinación de la plataforma de destino

Si abrimos la aplicación Excel, en el menú de la izquierda en la parte de abajo encontraremos el item 'Cuenta':

![image](https://github.com/user-attachments/assets/0e0f1fe6-0653-49b8-8273-3123571d5bd9)

Al pulsar 'Cuenta' encontraremos un panel dónde está la opción de 'Acerca de Excel':

![image](https://github.com/user-attachments/assets/d6af51b4-af91-42e3-a360-0060fcc57760)

En este punto encontraremos si tenemos la versión de 32 bits o de 64 bits:

![image](https://github.com/user-attachments/assets/a1cd93ac-55f0-4cd2-a1e9-569631348926)

En el ejemplo tenemos 32 bits:

![image](https://github.com/user-attachments/assets/d0fb4067-a285-4f57-8645-5639d2b04bec)

Entonces necesitamos utilizar la biblioteca compilada para esta plataforma de destino:

![image](https://github.com/user-attachments/assets/f9fac4ec-b2ab-4527-a733-4527a2b85d89)

Puede descargar la librería según sus necesidades:
* [VerifactuLib ARM64](https://github.com/mdiago/VeriFactu/blob/main/Interop/VerifactuLibs/VerifactuLib%20ARM64/Verifactu.dll)
* [VerifactuLib x64](https://github.com/mdiago/VeriFactu/blob/main/Interop/VerifactuLibs/VerifactuLib%20x64/Verifactu.dll)
* [VerifactuLib x86](https://github.com/mdiago/VeriFactu/blob/main/Interop/VerifactuLibs/VerifactuLib%20x86/Verifactu.dll)

Descargue el archivo dll de la plataforma que necesite. Tendrá que registrarla mediante el programa RegAsm.exe que se encuentra en la carpeta de su Net Framework (ejecutando la ventana de comandos como administrador):

**32 bits**
```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\regasm.exe "C:\Program Files (x86)\Irene Solutions SL\VerifactuLib\VeriFactu.dll" /register /codebase /tlb
```
**64 bits**
```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\regasm.exe "C:\Program Files (x86)\Irene Solutions SL\VerifactuLib\VeriFactu.dll" /register /codebase /tlb
```

Una vez registrada la biblioteca con RegAsm.exe podemos utilizar el componente COM desde VBA añadiendo la correspondiente referencia:

![image](https://github.com/user-attachments/assets/cd95d46d-c2ee-4b3c-9c0c-de9f9b43509a)

Después de este trabajo, ya podemos utilizar la funcionalidades de Verifactu. En el código siguiente ilustra la utilización de distintas funciones de la biblioteca:

```vbnet 
    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceID = "FR-VB-003"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "B44531218"
        .BuyerName = "WEFINZ SOLUTIONS SL"
        .Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE"
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxBase = 1000
        .TaxRate = 21
        .TaxAmount = 210
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
    
    Dim urlValidate As String
    urlValidate = invoice.GetUrlValidate ' Obtiene la url de validación de la factura
    
    Debug.Print urlValidate ' Muestra la url de validación
    
    Dim xmlRegistroAlta As String
    xmlRegistroAlta = invoice.GetRegistroAlta ' Obtiene el xml de alta de la factura
    
    Debug.Print xmlRegistroAlta ' Muestra el xml de alta
    
    Dim xmlRegistroAnulacion As String
    xmlRegistroAnulacion = invoice.GetRegistroAnulacion ' Obtiene el xml de anulación de la factura

    Debug.Print xmlRegistroAnulacion ' Muestra el xml de anulación
    
    ' Guarda la imágen del QR de validación en la ruta indicada
    invoice.GetValidateQr "C:\qr.bmp"
    
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV
    
    ' Resultado de la operación de anulación a la AEAT
    ' Esta prueba anula el alta anterior de la factura !!!
    Dim anulacionResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de anulación de la factura
    ' Esta prueba anula el alta anterior de la factura !!!
    Set anulacionResult = invoice.Delete
    
    ' Muestra el resultado del envío
    Debug.Print anulacionResult.ResultCode
    Debug.Print anulacionResult.ResultMessage
    Debug.Print anulacionResult.CSV


```
Ejemplo de trabajo con las funciones de configuración

```vbnet 

    Dim settings As New VfSettings
    
    ' Cargo la configuración
    settings.Load
    
    Debug.Print settings.SistemaInformaticoNombre
    
    ' Cambio el nombre del sistema informatico
    settings.SistemaInformaticoNombre = "VERIFACTU EXCEL"
    
    ' Cambio el nombre del archivo de configuración
    settings.SetConfigFileName ("MICONFIG.xml")
    
    ' Guardo la configuración
    settings.Save


```
Ejemplo validación NIF

```vbnet 

    Dim err As String
    
    err = invoice.GetNifErrors("19006851L", "IRENE SOLUTIONS")
    Debug.Print err ' Muestra errores NIF

```
<a name="comiteropfraisp"/>

## Interoperabilidad COM - Ejemplo Factura con Inversión del Sujeto Pasivo

En el siguiente ejemplo se muestra el envío de una factura con inversión del sujeto pasivo. Debemos indicar en el detalle de los impuestos la calificación operación 'S2'.

```vbnet 

    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceID = "003/ISP"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "B44531218"
        .BuyerName = "WEFINZ SOLUTIONS SL"
        .Text = "VENTA DE CHATARRA"
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxType = "S2"
        .TaxBase = 1000
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
  
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV

```

<a name="comiteropfrareq"/>

## Interoperabilidad COM - Ejemplo Factura Recargo de Equivalencia

Ejemplo de factura con recargo de equivalencia. En esta factura informamos también en los TaxItems del tipo de recargo de equivalencia y la cuota.

```vbnet 

    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceID = "2/REQUIV"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "12345678Z"
        .BuyerName = "AUTONOMO CONRECARGO EQUIVALENCIA"
        .Text = "VENTA EN RECARGO DE EQUIVALENCIA"
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxBase = 1000
        .TaxRate = 21
        .TaxAmount = 210
        .TaxRateSurcharge = 5.2
        .TaxAmountSurcharge = 52
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
  
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV


```

<a name="comiteropfraex"/>

## Interoperabilidad COM - Ejemplo Factura Exenta

Ejemplo de factura exenta. En esta factura informamos del tipo de exención en TaxItems. E1: Exenta por el artículo 20 (Exenciones en operaciones interiores).

```vbnet 

    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceID = "2/EXENTA"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "B44531212"
        .BuyerName = "WEFINZ SOLUTIONS SL"
        .Text = "CURSO DE FORMACION, SERVICIOS MEDICOS..."
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxException = "E1"
        .TaxBase = 1000
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
  
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV

```

<a name="comiteropfrarec"/>

## Interoperabilidad COM - Ejemplo Factura Rectificativa

En este ejemplo enviamos una factura rectificativa por diferencias (la más habitual).

```vbnet 

    Dim invoice As New Verifactu.VfInvoice ' Factura
    Dim taxItem As New Verifactu.VfTaxItem ' Línea de impuestos
    Dim recItem As New Verifactu.VfRectificationItem
    
    ' Datos factura
    With invoice
        .InvoiceType = "R1"
        .RectificationType = "I"
        .InvoiceID = "R004/RETIF"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "B44531218"
        .BuyerName = "WEFINZ SOLUTIONS SL"
        .Text = " PRUEBA DE FACTURA RECTIFICATIVA VERIFACTU"
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxBase = -1000
        .TaxRate = 21
        .TaxAmount = -210
    End With
    
    ' Información factura rectificada
    With recItem
        .InvoiceDate = DateTime.Now
        .InvoiceID = "FR0001"
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
    
    ' Añadimos la información de la factura rectificada a la factura
    invoice.InsertRectificationItem recItem
  
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As Verifactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV

```
<a name="comiteropfrarecs"/>

## Interoperabilidad COM - Ejemplo Factura Rectificativa por Sustitución

En este ejemplo enviamos una factura rectificativa por sustitución. Tenemos que informar datos de la factura sustituida.

```vbnet 

    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceType = "R1"
        .InvoiceID = "9/RECTIFS/100"
        .InvoiceDate = DateTime.Now
        .SellerID = "B12959755"
        .SellerName = "IRENE SOLUTIONS SL"
        .BuyerID = "B44531218"
        .BuyerName = "WEFINZ SOLUTIONS SL"
        .Text = "RECTIFICATIVA POR SUSTITUCION"
    End With
    
    ' Datos línea de impuestos
    With taxItem
        .TaxBase = 1000
        .TaxRate = 21
        .TaxAmount = 210
    End With
    
    ' Añadimos la línea de impuestos a la factura
    invoice.InsertTaxItem taxItem
    
    Dim substitution As New VeriFactu.VfTaxItem ' Información sustituida
    
    With substitution
        .TaxBase = 100
        .TaxAmount = 21
    End With
    
    invoice.SetSubstitution substitution
  
    ' Resultado de la operación de alta a la AEAT
    Dim altaResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de alta de la factura
    Set altaResult = invoice.Send
    
    ' Muestra el resultado del envío
    Debug.Print altaResult.ResultCode
    Debug.Print altaResult.ResultMessage
    Debug.Print altaResult.CSV


```

<a name="comiteropfraanul"/>

## Interoperabilidad COM - Ejemplo Anulación Factura

En este ejemplo anulamos la factura F-258 de 06/07/2025 que enviamos con anterioridad.

```vbnet 

    Dim invoice As New VeriFactu.VfInvoice ' Factura
    Dim taxItem As New VeriFactu.VfTaxItem ' Línea de impuestos
    
    ' Datos factura
    With invoice
        .InvoiceID = "F-258"
        .InvoiceDate = CDate("06/07/2025")
        .SellerID = "B44531218"
        .SellerName = "WEFINZ SOLUTIONS SL"
    End With
    
    ' Resultado de la operación de anulación a la AEAT
    Dim anulacionResult As VeriFactu.VfInvoiceResult
    
    ' Envía el registro de anulación de la factura
    Set anulacionResult = invoice.Delete
    
    ' Muestra el resultado del envío
    Debug.Print anulacionResult.ResultCode
    Debug.Print anulacionResult.ResultMessage
    Debug.Print anulacionResult.CSV


```

<a name="resend"/>

## Reenvío de una factura no enviada por fallo en las comunicaciones

Siempre puedes reintentar el envío, en caso de que exista el registro la AEAT te devolverá el mensaje "Registro de facturación duplicado."

En el siguiente ejemplo se vuelve a enviar el archivo xml de registro de alta correspondiente a una factura ya enviada:

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ-0028399", new DateTime(2025, 02, 17), "B72877814");

// Creamos el reenvío de la factura
var invoiceRetrySend = new InvoiceRetrySend(invoice);

// Envío sincrono sin control de flujo
invoiceRetrySend.Save();

// Envío asíncrono con control de flujo
// InvoiceQueue.ActiveInvoiceQueue.Add(invoiceRetrySend); 

```
<a name="checkerror"/>

## Subsanación de registros de facturación enviados

Si tras realizar un envío, detectamos un error, debemos realizar un envío de subsanación. Este envío supondrá la inclusión de un nuevo eslabón en la cadena de bloques, encadenado con el registro inmediatamente anterior.
Los envíos de subsanación únicamente se realizarán según establece la AEAT "siempre y cuando no se trate de una causa que exija la emisión de una factura rectificativa (u otro mecanismo contemplado en el Reglamento de Facturación) ni se anule la factura, se deberá generar un nuevo registro (“de subsanación”)".

Según las especificaciones de la AEAT podemos tener dos situaciones distintas:

* **Alta de subsanación:** Registro de facturación que ha sido enviado y con estado “Aceptado” o “AceptadoConErrores”. 

![image](https://github.com/user-attachments/assets/0f7c5846-8762-4f7f-aee9-4b663317c4a0)

```C#

////////////////////////////////////////////////////////////////////
//// 1. Envíamos una factura con la descripción operación errónea //
////////////////////////////////////////////////////////////////////            

// Creamos una instancia de la clase factura
var invoiceErr = new Invoice("GIT-EJ-0028351", new DateTime(2025, 03, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "DESCRIPCION ERRONEA",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 200,
            TaxAmount = 42
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntryErr = new InvoiceEntry(invoiceErr);

// Guardamos la factura
invoiceEntryErr.Save();

// Consultamos el estado
Debug.Print($"1. Factura con descipción errónea envíada con CSV:\n{invoiceEntryErr.CSV}");


//////////////////////////////////////////////////////////////////
// 2. Envíamos registro de subsanación                          //           
//////////////////////////////////////////////////////////////////


var invoiceOk = new Invoice("GIT-EJ-0028351", new DateTime(2025, 03, 15), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "DESCRIPCION CORRECTA",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 200,
            TaxAmount = 42
        }
    }
};

// Creamos la subsanación de la factura
var invoiceFix = new InvoiceFix(invoiceOk);

// Guardamos la subsanación
invoiceFix.Save();

// Consultamos el estado
Debug.Print($"1. Factura con descipción errónea envíada con CSV:\n{invoiceFix.CSV}");

```

* **Alta por rechazo:** Registro de facturación que ha sido enviado rechazado y por tanto no existe en la AEAT.

![image](https://github.com/user-attachments/assets/8a5c30a3-e7f1-46a9-8ef5-a448b0e9052e)

```C#

var invoiceEntryKo = new InvoiceEntry(invoiceKo);

var registroAlta = invoiceEntryKo.Registro as RegistroAlta;

// Establecemos los valores en arreglo a la documentación de la AEAT
registroAlta.Subsanacion = "S";
registroAlta.RechazoPrevio = RechazoPrevio.X;
registroAlta.RechazoPrevioSpecified = true;

// Ahora podemos ejecutar el envío inmediato con el método Save
invoiceEntryKo.Save();

// O podemos enviar al envío asíncrono de la cola de envíos (control de flujo)
InvoiceQueue.ActiveInvoiceQueue.Add(invoiceEntryKo);

```

|Tipo|Valores|
|--------|---------|
|**Alta de subsanación:**|Subsanacion='S'|
|**Alta por rechazo:**|RechazoPrevio='X' y Subsanacion='S'|


<a name="entryTI"/>

## Reenvío por incidencia técnica de un registro no enviado previamente

Por un problema técnico hemos generado la factura pero no hemos podido en su momento realizar el envío, no hemos utilizado InvoiceEntry.Save() y por lo tanto la factura no existe en el ámbito de datos de la biblioteca, aunque si en el SIF que la utiliza como componente.
En estos casos podemos utilizar la clase invoiceEntryTI como en el siguiente ejemplo. En este caso el envío marcara el campo indicado:

<img width="440" height="220" alt="image" src="https://github.com/user-attachments/assets/eee198c0-bd01-4fa5-b394-0adf9ab2ade5" />


```C#
// Creamos una instacia de la clase factura
var invoice = new Invoice("TEST-BCH-20260429-0004", new DateTime(2026, 09, 24), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Creamos la entrada de la factura
var invoiceEntryTI = new InvoiceEntryTI(invoice);

// Guardamos la factura
invoiceEntryTI.Save();

// Consultamos el estado
Debug.Print($"Respuesta de la AEAT:\n{invoiceEntryTI.Status}, {invoiceEntryTI.CSV}");


```

<a name="queries"/>

## Consulta de datos AEAT

```C#

var invoiceQuery = new InvoiceQuery("B12959755", "IRENE SOLUTIONS SL");

// Consulta facturas emitidas
var salesResponse = invoiceQuery.GetSales("2025", "01");

// Consulta facturas recibidas
var puchasesResponse = invoiceQuery.GetPurchases("2025", "02");

// Lista de objetos Invoice a partir de la respuesta AEAT facturas emitidas
var salesInvoices = InvoiceQuery.GetInvoices(salesResponse);

// Lista de objetos Invoice a partir de la respuesta AEAT facturas recibidas
var puchasesInvoices = InvoiceQuery.GetInvoices(puchasesResponse);

```
<a name="reset"/>

## Paso a producción del sistema

Para reiniciar el sistema en el momento del paso a producción tenemos que realizar las siguientes tareas:

1. Cambiar en la configuración a los endpoints de producción
2. Eliminar todos los archivos de pruebas del sistema

## Ejemplo de reinicio del sistema

```C#
// Cambio configuración a los endpoints de producción
Settings.Current.VeriFactuEndPointPrefix = VeriFactuEndPointPrefixes.Prod;
Settings.Current.VeriFactuEndPointValidatePrefix = VeriFactuEndPointPrefixes.ProdValidate;

// Guardo los cambios
Settings.Save();

// Hago un reset del sistema eliminando los envios,
// respuestas, logs y cadenas de bloques de pruebas:
// Blockchains, Inbox, Invoices, Log, Outbox.

Directory.Delete(Settings.Current.BlockchainPath, true);
Directory.Delete(Settings.Current.InboxPath, true);
Directory.Delete(Settings.Current.InvoicePath, true);
Directory.Delete(Settings.Current.LogPath, true);
Directory.Delete(Settings.Current.OutboxPath, true);

```
Es importante que tras cambiar los endpoints de la configuración y vaciar los directorios de trabajo de la librería, **forcemos el reinicio de la misma**.
Si continuamos trabajando con ella, todavía tendrá datos en memoria que producirán errores.

<a name="invoiceperiodexport"/>

## Exportación de registros de facturación

La biblioteca permite recuperar y exportar los registros de facturación correspondientes a un determinado emisor y período mediante la clase `InvoicePeriodExport`.

Esta funcionalidad resulta especialmente relevante en sistemas NO VERI*FACTU, en los que los registros de facturación son conservados localmente por el sistema informático de facturación.

Para realizar la exportación se indica el NIF del emisor y el período que se desea recuperar, expresado en formato `yyyyMM`.

Por ejemplo, para recuperar los registros correspondientes a septiembre de 2026:

```csharp
using VeriFactu.DataStore;

// NIF del emisor.
var sellerID = "B12959755";

// Período en formato yyyyMM.
var period = "202609";

// Recuperamos los registros de facturación del período.
var invoicePeriodExport =
    new InvoicePeriodExport(sellerID, period);
```

Durante la creación de `InvoicePeriodExport`, la biblioteca recupera la información de la cadena de registros de facturación correspondiente al período y localiza los archivos XML originales asociados a cada uno de sus eslabones.

Además, comprueba que los identificadores `BlockchainLinkID` de los registros recuperados sean consecutivos. Si se detecta una ruptura de la secuencia o no puede localizarse alguno de los archivos XML correspondientes, se lanzará una excepción.

La clase proporciona, entre otras, las siguientes propiedades:

| Propiedad | Descripción |
| --- | --- |
| `SellerID` | NIF del emisor de los registros. |
| `Period` | Período recuperado en formato `yyyyMM`. |
| `InvoicePeriodExportFiles` | Lista de registros recuperados durante el período. |
| `Start` | Fecha de creación del primer registro del período. |
| `End` | Fecha de creación del último registro del período. |
| `First` | Primer registro del período. |
| `Last` | Último registro del período. |
| `Registrations` | Número de registros de alta. |
| `Cancellations` | Número de registros de anulación. |
| `TotalTaxAmount` | Suma de `CuotaTotal` de los registros de alta del período. |
| `TotalAmount` | Suma de `ImporteTotal` de los registros de alta del período. |

Los totales `TotalTaxAmount` y `TotalAmount` se calculan exclusivamente sobre los registros de alta. Los registros de anulación se contabilizan en `Cancellations`, pero no minoran estos importes.

Por ejemplo:

```csharp
var invoicePeriodExport =
    new InvoicePeriodExport("B12959755", "202609");

Console.WriteLine($"Emisor: {invoicePeriodExport.SellerID}");
Console.WriteLine($"Período: {invoicePeriodExport.Period}");
Console.WriteLine($"Desde: {invoicePeriodExport.Start}");
Console.WriteLine($"Hasta: {invoicePeriodExport.End}");
Console.WriteLine($"Altas: {invoicePeriodExport.Registrations}");
Console.WriteLine($"Anulaciones: {invoicePeriodExport.Cancellations}");
Console.WriteLine($"Cuota total: {invoicePeriodExport.TotalTaxAmount}");
Console.WriteLine($"Importe total: {invoicePeriodExport.TotalAmount}");
```

### Exportación a un archivo ZIP

Los registros correspondientes al período pueden exportarse a un archivo ZIP mediante el método `ExportToZip`.

```csharp
var invoicePeriodExport =
    new InvoicePeriodExport("B12959755", "202609");

// Ruta donde se generará el archivo ZIP.
var zipFilePath = @"C:\Exportaciones\Facturas-202609.zip";

// Exportamos los registros.
invoicePeriodExport.ExportToZip(zipFilePath);
```

El archivo ZIP contendrá los archivos XML originales correspondientes a los registros recuperados.

La exportación no vuelve a generar los registros a partir de los datos de las facturas, sino que incorpora al ZIP los archivos XML previamente conservados por la biblioteca.

Los archivos originales tampoco son eliminados después de realizar la exportación, por lo que esta operación no altera su conservación.


<a name="invoiceperiodexportfile"/>

## Registros de una exportación de facturación

Cada uno de los registros recuperados mediante `InvoicePeriodExport` está representado por una instancia de la clase `InvoicePeriodExportFile`.

La colección de estos objetos se encuentra disponible mediante la propiedad:

```csharp
InvoicePeriodExportFiles
```

Por ejemplo, pueden recorrerse todos los registros correspondientes a un período de la siguiente forma:

```csharp
var invoicePeriodExport =
    new InvoicePeriodExport("B12959755", "202609");

foreach (var file in invoicePeriodExport.InvoicePeriodExportFiles)
{
    Console.WriteLine($"BlockchainLinkID: {file.BlockchainLinkID}");
    Console.WriteLine($"Factura: {file.InvoiceID}");
    Console.WriteLine($"Emisor: {file.SellerID}");
    Console.WriteLine($"Fecha factura: {file.InvoiceDate}");
    Console.WriteLine($"Fecha creación: {file.Created}");
    Console.WriteLine($"Archivo: {file.InvoiceFilePath}");
    Console.WriteLine($"Anulación: {file.IsInvoiceCancellation}");
}
```

`InvoicePeriodExportFile` relaciona la información almacenada en la cadena de registros de facturación con el archivo XML original conservado por la biblioteca.

Entre sus propiedades públicas se encuentran:

| Propiedad | Descripción |
| --- | --- |
| `BlockchainLinkID` | Identificador secuencial del eslabón dentro de la cadena de registros de facturación. |
| `InvoiceID` | Número o identificador de la factura. |
| `SellerID` | NIF del emisor. |
| `InvoiceDate` | Fecha de expedición de la factura. |
| `Created` | Fecha y hora de generación del registro. |
| `InvoiceFilePath` | Ruta del archivo XML original conservado. |
| `InvoiceSellerDir` | Directorio de almacenamiento correspondiente al emisor. |
| `InvoiceSellerYearDir` | Directorio de almacenamiento correspondiente al emisor y año. |
| `IsInvoiceCancellation` | Indica si el registro corresponde a una anulación. |
| `Record` | Registro de facturación deserializado desde el archivo XML. |
| `HashTextInput` | Cadena de datos utilizada para el cálculo de la huella del registro. |

La propiedad `Record` permite acceder directamente al registro de facturación recuperado del XML.

Por ejemplo:

```csharp
using VeriFactu.Xml.Factu.Alta;
using VeriFactu.Xml.Factu.Anulacion;

var invoicePeriodExport =
    new InvoicePeriodExport("B12959755", "202609");

foreach (var file in invoicePeriodExport.InvoicePeriodExportFiles)
{
    if (file.Record is RegistroAlta alta)
    {
        Console.WriteLine(
            $"Alta {file.BlockchainLinkID}: {alta.IDFactura.NumSerieFactura}");
    }
    else if (file.Record is RegistroAnulacion anulacion)
    {
        Console.WriteLine(
            $"Anulación {file.BlockchainLinkID}: " +
            $"{anulacion.IDFactura.NumSerieFacturaAnulada}");
    }
}
```

Al construir cada `InvoicePeriodExportFile`, la biblioteca comprueba además la correspondencia entre el eslabón almacenado en la cadena y el archivo XML localizado.

De esta forma, la exportación no se limita a enumerar archivos existentes en un directorio, sino que relaciona cada registro de la cadena con el XML que le corresponde y verifica su consistencia antes de incorporarlo al conjunto de registros del período.

<a name="sign"/>

## Utilidades para sistemas NO VERI*FACTU - Firma Xades registros

Aunque la biblioteca VeriFactu ha sido diseñada para el funcionamiento exclusivo como sistema VERI*FACTU, hemos incorporado la funcionalidad de firma Xades para los registros, con objeto de que los usuarios que quieran extender su uso a NO VERI*FACTU tengan más facilidades.

### Firma registro de alta y de baja correspondiente a una misma factura

En el siguiente ejemplo vamos a firmar los registro de alta y baja de una factura

```C#

// Creamos una instancia de la clase factura
var invoice = new Invoice("GIT-EJ25-0011799856", new DateTime(2025, 4, 22), "B72877814")
{
    InvoiceType = TipoFactura.F1,
    SellerName = "WEFINZ GANDIA SL",
    BuyerID = "B44531218",
    BuyerName = "WEFINZ SOLUTIONS SL",
    Text = "PRESTACION SERVICIOS DESARROLLO SOFTWARE",
    TaxItems = new List<TaxItem>() {
        new TaxItem()
        {
            TaxRate = 4,
            TaxBase = 10,
            TaxAmount = 0.4m
        },
        new TaxItem()
        {
            TaxRate = 21,
            TaxBase = 100,
            TaxAmount = 21
        }
    }
};

// Ahora obtenemos el controlador de la cadena de bloques del vendedor
var blockchain = Blockchain.Get(invoice.SellerID);

// Obtenemos una instancia de la clase RegistroAlta a partir de
// la instancia del objeto de negocio Invoice
var registroAlta = invoice.GetRegistroAlta();

// Añadimos el registro de alta a la cadena de bloques
blockchain.Add(registroAlta);
            
var certificate = Wsd.GetCertificate();

if(!certificate.HasPrivateKey)
    throw new Exception("El certificado no tiene clave privada. Es necesario para" +
        " utilizar la funcionalidad de firma un certificado con la clave privada.");

// Firmamos
var signer = new Signer(certificate);

var signedXml = signer.Sign(registroAlta);

// Guardamos el xml firmado
File.WriteAllBytes(@"C:\Users\manuel\Downloads\test\RegistroAlta.Signed.xml", signedXml);

// Obtenemos una instancia de la clase RegistroAnulacion a partir de
// la instancia del objeto de negocio Invoice
var registroRegistroAnulacion = invoice.GetRegistroAnulacion();

// Añadimos el registro de anulación
blockchain.Add(registroRegistroAnulacion);

// Firmamos
signedXml = signer.Sign(registroRegistroAnulacion);

// Guardamos el xml firmado
File.WriteAllBytes(@"C:\Users\manuel\Downloads\test\RegistroAnulacion.Signed.xml", signedXml);


 ```

<a name="checkerr"/>

## Comprobación de errores

Adjuntamos un ejemplo de rutina mediante la que se pueden detectar errores en los registros del sistema.

```C#

private void EjChekErrors()
{

    // Recupero un diccionario con los vendedores que tienen documentos envíados en el sistema
    var sellers = Seller.GetSellers();

    foreach (var seller in sellers)
    {

        var sellerID = seller.Key;
        var periodOutboxes = seller.Value;

        Debug.Print($"EMISOR: {sellerID}");

        foreach (var periodOutbox in periodOutboxes)
        {

            var periodID = periodOutbox.PeriodID;

            Debug.Print($"EMISOR: {sellerID} PERIODO: {periodID}");

            try
            {

                var docSet = new DocumentSet(sellerID, periodID);

                docSet.LoadDocuments();

                var errors = docSet.GetErrors();

                foreach (KeyValuePair<string, DocumentBox> doc in errors)
                {

                    var docOut = doc.Value;
                    var docIn = docSet.GetDocumentInbox(doc.Key);
                    var msg = $"{docOut}: ";
                    msg += (docIn == null) ? "NO EXISTE NINGUNA RESPUESTA DE LA AEAT" : string.Join("/", docIn.Records);

                    Debug.Print(msg);

                }

            }
            catch (Exception ex)
            {

                Debug.Print($"!!!!!!! ERROR AL REVISAR [EMISOR: {sellerID} PERIODO: {periodID}] => {ex.Message}");
                continue;

            }

        }

    }

}

 ```

[Funcionamiento como sistema NO VERI*FACTU](#noverifactu) <a name="noverifactu"/>

## Funcionamiento como sistema NO VERI*FACTU

Además del funcionamiento como sistema VERI*FACTU, la biblioteca permite su utilización como sistema de emisión de facturas verificables en modalidad **NO VERI*FACTU** a partir de la versión v1.0.68-release.

En esta modalidad los registros de facturación no son remitidos automáticamente a la AEAT. El sistema debe conservarlos localmente garantizando su integridad, trazabilidad, inalterabilidad y encadenamiento, así como generar y conservar los registros de eventos exigidos para este modo de funcionamiento.

La biblioteca gestiona automáticamente estos procesos, incluyendo:

- conservación local de los registros de facturación;
- firma electrónica de los registros conservados;
- encadenamiento de los registros de facturación;
- generación, firma, encadenamiento y conservación de registros de eventos;
- comprobación de anomalías en registros de facturación;
- comprobación de anomalías en registros de eventos;
- generación periódica de resúmenes de eventos;
- exportación de registros de facturación;
- exportación de registros de eventos;
- remisión de registros de facturación a la AEAT cuando exista un requerimiento.

El funcionamiento ordinario de las clases de facturación no cambia. La principal diferencia es que, en modo NO VERI*FACTU, los registros generados se conservan localmente en lugar de ser remitidos automáticamente a la AEAT.


### Activación del modo NO VERI*FACTU

El modo de funcionamiento se establece mediante la propiedad:

```csharp
Settings.Current.IsNotVerifactu
```

Cuando su valor es nulo o una cadena vacía, la biblioteca funciona en modo VERI*FACTU.

Cualquier valor no vacío activa el funcionamiento como sistema NO VERI*FACTU.

Por ejemplo:

```csharp
Settings.Current.IsNotVerifactu = "X";
Settings.Save();
```

Esta configuración debe considerarse una configuración persistente de la instalación.

La inicialización del modo NO VERI*FACTU se realiza durante la inicialización de `Settings`. Por este motivo, cuando se modifica por primera vez esta propiedad, el nuevo modo debe encontrarse ya guardado en `Settings.xml` en el siguiente inicio de la aplicación.

No debe utilizarse esta propiedad para cambiar dinámicamente entre los modos VERI*FACTU y NO VERI*FACTU durante la ejecución de la aplicación.

Al iniciarse una instalación configurada como NO VERI*FACTU, la biblioteca inicializa automáticamente:

- la cadena de registros de facturación;
- la cadena de registros de eventos;
- la cola de procesamiento de eventos.

El consumidor de la biblioteca no necesita inicializar manualmente ninguno de estos componentes.


### Generación y conservación de registros de facturación

La generación de facturas continúa realizándose utilizando las mismas clases empleadas en el funcionamiento VERI*FACTU.

La diferencia fundamental se encuentra en el tratamiento posterior del registro.

En modo NO VERI*FACTU, el registro generado no se remite automáticamente a la AEAT, sino que es firmado electrónicamente y conservado localmente por la biblioteca.

Los registros de facturación se almacenan individualmente en formato XML dentro del directorio configurado mediante:

```csharp
Settings.Current.InvoicePath
```

y su información de encadenamiento se conserva mediante la cadena correspondiente al obligado tributario dentro de:

```csharp
Settings.Current.BlockchainPath
```

La biblioteca mantiene cadenas independientes para cada obligado tributario gestionado por la instalación.


### Firma electrónica de los registros

Los registros de facturación generados en modo NO VERI*FACTU son firmados electrónicamente antes de su conservación.

La firma forma parte del registro XML conservado y debe mantenerse junto con el registro original.

Esta circunstancia resulta especialmente importante en operaciones posteriores, como la exportación o la remisión por requerimiento, ya que la biblioteca trabaja con el registro XML original previamente firmado y conservado.

Los registros no deben regenerarse posteriormente a partir de los datos de las facturas ni volver a firmarse para estas operaciones.


[Registros de eventos NO VERI*FACTU](#eventosnoverifactu) <a name="eventosnoverifactu"/>

## Registros de eventos NO VERI*FACTU

Los sistemas NO VERI*FACTU deben mantener, además de los registros de facturación, una cadena independiente de registros de eventos.

La biblioteca gestiona automáticamente la generación, firma, encadenamiento y conservación de estos registros.

Cada obligado tributario dispone de su propia cadena de eventos.

La persistencia de las cadenas se realiza dentro del directorio:

```csharp
Settings.Current.EventChainPath
```

mientras que los XML correspondientes a los eventos generados se almacenan en:

```csharp
Settings.Current.EventPath
```

Los registros se organizan por obligado tributario y año, tal y como se describe en el apartado [Sistema de archivos](#sistemadearchivos).


### Eventos gestionados por la biblioteca

La implementación actual contempla los siguientes tipos de eventos:

| Tipo | Descripción |
| --- | --- |
| `01` | Inicio del funcionamiento del sistema como NO VERI*FACTU. |
| `02` | Fin del funcionamiento del sistema como NO VERI*FACTU. |
| `03` | Inicio del proceso de detección de anomalías en los registros de facturación. |
| `04` | Detección de anomalías en los registros de facturación. |
| `05` | Inicio del proceso de detección de anomalías en los registros de eventos. |
| `06` | Detección de anomalías en los registros de eventos. |
| `08` | Exportación de registros de facturación correspondientes a un período. |
| `09` | Exportación de registros de eventos correspondientes a un período. |
| `10` | Resumen de eventos del período. |
| `90` | Otros eventos del sistema informático. |

La generación de estos eventos forma parte de la infraestructura interna de la biblioteca y, salvo las operaciones públicas que provocan su generación, no requiere intervención del consumidor.


### Inicio del sistema

Al inicializarse la biblioteca en modo NO VERI*FACTU se genera, para cada obligado tributario existente, el evento:

```text
01 - Inicio del funcionamiento del sistema como NO VERI*FACTU
```

A continuación se ejecutan automáticamente los procesos de comprobación de anomalías correspondientes a los registros de facturación y a los registros de eventos.

De esta forma, la biblioteca comprueba el estado de la información persistente existente al iniciar una nueva sesión de funcionamiento.


### Detección de anomalías en registros de facturación

Al inicio del sistema se genera el evento:

```text
03 - Inicio del proceso de detección de anomalías en los registros de facturación
```

La biblioteca comprueba la información persistente correspondiente a los registros de facturación.

Cuando se detectan anomalías se generan los correspondientes registros:

```text
04 - Detección de anomalías en los registros de facturación
```

Este proceso permite detectar inconsistencias entre la información conservada y las cadenas de registros de facturación.


### Detección de anomalías en registros de eventos

La biblioteca realiza igualmente una comprobación de los registros de eventos conservados.

El proceso comienza mediante el evento:

```text
05 - Inicio del proceso de detección de anomalías en los registros de eventos
```

Cuando se detecta alguna anomalía se genera un registro:

```text
06 - Detección de anomalías en los registros de eventos
```

La comprobación se realiza una vez procesados los eventos anteriores pendientes, evitando que el propio evento de inicio de auditoría interfiera en la información que está siendo comprobada.

Entre la información utilizada para identificar un registro de evento anómalo se encuentran su tipo de evento, fecha y hora y huella.


### Resumen periódico de eventos

La biblioteca genera registros:

```text
10 - Resumen de eventos
```

que contienen información resumida sobre la actividad producida durante el período correspondiente.

Los resúmenes se generan periódicamente durante el funcionamiento del sistema y también antes de su cierre.

El período utilizado para el resumen comienza a partir del resumen anterior o, si todavía no existe, desde el inicio del funcionamiento del sistema.

La generación y gestión de estos resúmenes es automática y no requiere intervención del consumidor de la biblioteca.


### Finalización del sistema

Para finalizar correctamente los procesos internos iniciados por la biblioteca debe utilizarse:

```csharp
Settings.End();
```

Por ejemplo, al finalizar la aplicación:

```csharp
try
{
    // Ejecución de la aplicación.
}
finally
{
    Settings.End();
}
```

En modo NO VERI*FACTU, `Settings.End()` solicita la finalización de la cola de eventos.

Antes de finalizar definitivamente se procesan los eventos pendientes y, para cada obligado tributario correspondiente, se generan:

1. el resumen final del período mediante un evento `10`;
2. el evento `02`, correspondiente al fin del funcionamiento del sistema como NO VERI*FACTU.

Por este motivo es importante permitir una finalización ordenada de la biblioteca y evitar, siempre que sea posible, terminar abruptamente el proceso de la aplicación.


[Exportación de registros de eventos](#eventperiodexport) <a name="eventperiodexport"/>

## Exportación de registros de eventos

La clase `EventPeriodExport` permite recuperar los registros de eventos correspondientes a un determinado obligado tributario y período.

El período se expresa en formato `yyyyMM`.

Por ejemplo:

```csharp
using VeriFactu.DataStore;

var sellerID = "B12959755";
var period = "202609";

var eventPeriodExport =
    new EventPeriodExport(sellerID, period);
```

Durante la creación del objeto, la biblioteca lee la cadena de eventos correspondiente al período y localiza cada uno de los XML asociados.

También comprueba que los valores `EventChainLinkID` sean consecutivos.

Si no existe información para el período solicitado, falta alguno de los XML correspondientes o se detecta una ruptura de la secuencia, se lanzará una excepción.

La clase proporciona, entre otras, las siguientes propiedades:

| Propiedad | Descripción |
| --- | --- |
| `SellerID` | NIF del obligado tributario. |
| `Period` | Período recuperado en formato `yyyyMM`. |
| `EventPeriodExportFiles` | Registros de eventos incluidos en la exportación. |
| `First` | Primer evento del período. |
| `Last` | Último evento del período. |
| `Start` | Fecha y hora del primer evento. |
| `End` | Fecha y hora del último evento. |
| `Events` | Número de registros de eventos recuperados. |
| `CsvDir` | Directorio que contiene la cadena de eventos. |
| `CsvFile` | Archivo CSV correspondiente al período. |
| `CsvLines` | Líneas de la cadena de eventos correspondientes al período. |

Por ejemplo:

```csharp
var eventPeriodExport =
    new EventPeriodExport("B12959755", "202609");

Console.WriteLine($"Emisor: {eventPeriodExport.SellerID}");
Console.WriteLine($"Período: {eventPeriodExport.Period}");
Console.WriteLine($"Desde: {eventPeriodExport.Start}");
Console.WriteLine($"Hasta: {eventPeriodExport.End}");
Console.WriteLine($"Eventos: {eventPeriodExport.Events}");
```

Los registros pueden exportarse a un archivo ZIP mediante:

```csharp
var eventPeriodExport =
    new EventPeriodExport("B12959755", "202609");

eventPeriodExport.ExportToZip(
    @"C:\Exportaciones\Eventos-202609.zip");
```

El archivo ZIP contiene los XML originales de los registros de eventos correspondientes al período.

La exportación no elimina ni modifica los archivos originales conservados por la biblioteca.


[Registros de una exportación de eventos](#eventperiodexportfile) <a name="eventperiodexportfile"/>

## Registros de una exportación de eventos

Cada registro recuperado mediante `EventPeriodExport` está representado por una instancia de `EventPeriodExportFile`.

Puede accederse a ellos mediante:

```csharp
var eventPeriodExport =
    new EventPeriodExport("B12959755", "202609");

foreach (var file in eventPeriodExport.EventPeriodExportFiles)
{
    Console.WriteLine(file.EventChainLinkID);
    Console.WriteLine(file.EventFilePath);
    Console.WriteLine(file.Created);
}
```

Cada instancia relaciona un eslabón de la cadena de eventos con el archivo XML original conservado por la biblioteca.

De esta forma, la exportación verifica la correspondencia entre la cadena persistente y los registros XML antes de incorporarlos al conjunto correspondiente al período.


[Remisión por requerimiento](#remisionrequerimiento) <a name="remisionrequerimiento"/>

## Remisión de registros de facturación por requerimiento

Los sistemas NO VERI*FACTU no remiten ordinariamente sus registros de facturación a la AEAT.

No obstante, cuando la AEAT requiera formalmente su remisión, la biblioteca permite enviar los registros previamente conservados mediante la clase:

```csharp
InvoicePeriodReq
```

Esta funcionalidad sólo está disponible cuando el sistema está configurado como NO VERI*FACTU.

Si se intenta crear una instancia de `InvoicePeriodReq` mientras el sistema funciona en modo VERI*FACTU, la biblioteca lanzará una excepción.


### Creación del requerimiento

Para preparar la remisión se indica el NIF del obligado tributario y el período requerido por la AEAT:

```csharp
using VeriFactu.Business;

var requirement =
    new InvoicePeriodReq(
        "B12959755",
        "202609");
```

Durante la creación del objeto, la biblioteca recupera los registros de facturación conservados correspondientes al período solicitado.

También obtiene de los propios registros el nombre o razón social del obligado a la emisión.


### Obtención del XML sin realizar el envío

Puede obtenerse el XML correspondiente a la remisión sin realizar ninguna comunicación con la AEAT mediante:

```csharp
var requirement =
    new InvoicePeriodReq(
        "B12959755",
        "202609");

byte[] xml =
    requirement.GetXml(
        "202609000001");
```

La referencia del requerimiento debe ser la indicada por la AEAT.

Debe ser alfanumérica, no puede estar vacía y no puede superar los 18 caracteres.


### Envío del requerimiento a la AEAT

La remisión puede realizarse mediante el método `Send`:

```csharp
var requirement =
    new InvoicePeriodReq(
        "B12959755",
        "202609");

var responses =
    requirement.Send(
        "202609000001");
```

El método devuelve una lista con las respuestas recibidas de la AEAT.

También puede indicarse expresamente el certificado electrónico:

```csharp
var responses =
    requirement.Send(
        "202609000001",
        certificate);
```

Los registros son enviados utilizando el servicio específico de remisión por requerimiento configurado mediante:

```csharp
Settings.Current.VeriFactuEndPointReqPrefix
```


### Envío de grandes volúmenes de registros

La biblioteca divide automáticamente la remisión en lotes de un máximo de 1.000 registros.

El consumidor no necesita realizar manualmente esta división.

En cada envío se informa de la referencia del requerimiento y se indica a la AEAT si se trata o no del último lote correspondiente al mismo.


### Conservación de los registros originales

La remisión por requerimiento utiliza los registros XML previamente conservados por la biblioteca.

Estos registros incluyen la firma electrónica original generada cuando fueron creados.

La biblioteca no reconstruye los registros a partir de los datos actuales de las facturas ni vuelve a firmarlos para realizar la remisión.

Este comportamiento garantiza que los registros remitidos sean los mismos registros que fueron generados, firmados, encadenados y conservados originalmente por el sistema.

La remisión tampoco elimina los registros de su almacenamiento local.


### Endpoint de remisión por requerimiento

La URL utilizada para estas comunicaciones es independiente del endpoint utilizado para los envíos ordinarios VERI*FACTU.

Se configura mediante:

```csharp
Settings.Current.VeriFactuEndPointReqPrefix
```

La configuración por defecto utiliza el entorno de pruebas de la AEAT.

Antes de trabajar en producción deberá configurarse el endpoint correspondiente al entorno de producción, del mismo modo que se realiza con el resto de servicios de la AEAT.


[Conservación y copias de seguridad NO VERI*FACTU](#backupnoverifactu) <a name="backupnoverifactu"/>

## Conservación y copias de seguridad en sistemas NO VERI*FACTU

En un sistema NO VERI*FACTU la información almacenada localmente adquiere especial importancia, ya que constituye la información persistente utilizada por la biblioteca para conservar y verificar los registros de facturación y de eventos.

Deben protegerse especialmente los directorios:

```text
Blockchains
Invoices
EventChains
Events
```

Estos directorios contienen información relacionada entre sí:

- `Blockchains` contiene la persistencia de las cadenas de registros de facturación;
- `Invoices` contiene los XML originales de los registros de facturación;
- `EventChains` contiene la persistencia de las cadenas de registros de eventos;
- `Events` contiene los XML originales de los registros de eventos.

No deben considerarse archivos temporales ni reconstruirse posteriormente a partir de la base de datos de la aplicación.

Se recomienda incluir todo el directorio de trabajo de VeriFactu dentro de la política de copias de seguridad del sistema y conservar conjuntamente todos sus componentes.

La restauración parcial o la manipulación manual de alguno de estos archivos puede provocar inconsistencias entre las cadenas y los XML conservados, que podrán ser detectadas por los mecanismos de comprobación de anomalías de la biblioteca.
