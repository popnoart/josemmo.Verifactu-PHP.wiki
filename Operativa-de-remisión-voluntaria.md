## 9. Anexo II: Operativa de remisión voluntaria «VERI*FACTU»

En la remisión voluntaria los obligados tributarios remitirán inmediatamente a la Administración tributaria, de forma automática y segura por medios electrónicos, todos los registros de facturación generados en sus sistemas informáticos.

### 9.1. Operativa: Alta de un registro de facturación.

#### 9.1.1. Alta inicial (“normal”) del registro de facturación.

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ALTA** | - Alta inicial (“normal”) del registro de facturación. Es el alta habitual de un registro de facturación. | - No informar `<Subsanacion>` o información con valor `N`<br>- No informar `<RechazoPrevio>` o información con valor `N` | El registro de facturación no debe existir previamente en SIF del obligado / AEAT. | Alta del registro de facturación con los nuevos datos. |

En el registro de alta se incluirá la propia huella (según las especificaciones dadas en el documento de huella de la sede electrónica de la AEAT) del registro de facturación. Como siempre, el encadenamiento debe ser con el registro de facturación inmediatamente anterior, por orden cronológico de generación de registros de facturación en el SIF.

#### 9.1.2. Subsanación del registro de facturación.

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ALTA DE SUBSANACIÓN** | Alta para la subsanación de un registro de facturación ya generado/remitido anteriormente. <br>• Es la subsanación habitual de un registro de facturación cuando no se exige la emisión de una factura rectificativa (o otro mecanismo contemplado en el Reglamento de Facturación). | `<Subsanacion>=S` <br>• No informar `<RechazoPrevio>` o informarlo con valor `N` | El registro de facturación debe existir previamente en SIF del obligado / AEAT. | Con él se deja constancia de los nuevos datos que deben ser tenidos en cuenta. |

Cuando sea necesario subsanar la información que contiene un registro de facturación que ha sido enviado y con estado “Aceptado” o “AceptadoConErrores” por la AEAT, siempre y cuando no se trate de una causa que exija la emisión de una factura rectificativa (o otro mecanismo contemplado en el Reglamento de Facturación) ni se anule la factura, se deberá generar un nuevo registro (“de subsanación”), con la misma clave de registro original que se quiere subsanar, ya con los datos completos y correctos, que será remitido dentro de un nuevo fichero o mensaje de envío a la AEAT.

El registro original no se puede modificar, por lo que permanecerá inalterado.

En el nuevo registro subsanado se incluirá la propia huella (según se indica en el documento de huella) del registro de facturación. Como siempre, el encadenamiento debe ser con el registro de facturación inmediatamente anterior (sea de alta o de anulación), por orden cronológico de generación de registros de facturación en el SIF.

#### 9.1.3. Alta, tras un rechazo previo del registro de facturación de alta inicial (y que, por tanto, no existe aún en la AEAT).

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ALTA POR RECHAZO** | - Alta por rechazo del registro de facturación de alta inicial (y que, por tanto, no existe aún en la AEAT).<br>- Es la subsanación de datos de un registro de facturación de alta inicial, cuando no se exige la emisión de una factura rectificativa (u otro mecanismo contemplado en el Reglamento de Facturación). | - `<Subsanacion>=S`<br>- `<RechazoPrevio>=X` | - La clave única del registro de facturación no debe existir previamente en la AEAT.<br>- El alta previa del registro de facturación fue rechazada. | Alta del registro de facturación con los nuevos datos. |

Cuando sea necesario subsanar la información de un registro de facturación de alta inicial, que ha sido rechazado (y que, por tanto, no existe aún en la AEAT), siempre y cuando no se trate de una causa que exija la emisión de una factura rectificativa (u otro mecanismo contemplado en el Reglamento de Facturación) ni se anule la factura, se deberá generar un nuevo registro “de subsanación” de alta inicial por rechazo, ya con los datos completos y correctos, que será enviado a la AEAT.

El registro original no se puede modificar, por lo que permanecerá inalterado.

En el nuevo registro subsanado se incluirá la propia huella (según las especificaciones dadas en el documento de huella de la sede electrónica de la AEAT) del registro de facturación. Como siempre, el encadenamiento debe ser con el registro de facturación inmediatamente anterior (sea de alta o de anulación), por orden cronológico de generación de registros de facturación en el SIF.

---

### 9.2. Operativa: Anulación de un registro de facturación.

#### 9.2.1. Anulación del registro de facturación.

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ANULACIÓN** | - Anulación de registro de facturación ya generado/remitido.<br>- Es la anulación habitual de un registro de facturación cuando no se exige la emisión de una factura rectificativa (u otro mecanismo contemplado en el Reglamento de Facturación). | - No informar `<SinRegistroPrevio>` o informarlo con valor `N`<br>- No informar `<RechazoPrevio>` o informarlo con valor `N` | - El registro de facturación debe existir previamente en SIF del obligado / AEAT.<br>- El registro a anular puede ser de alta o de anulación (en rogo caso, deja constancia de los nuevos datos a tener en cuenta). | Anula el registro de facturación registrado dejando los nuevos datos. |

Cuando se trate de una operación incorrecta (casos excluidos de poder emitir una factura rectificativa u otro mecanismo contemplado en el Reglamento de Facturación), como por ejemplo que se haya expedido una factura por error cuando no ha habido una auténtica venta, deberá realizarse además una ANULACIÓN de la operación original procediendo a generar un registro de facturación de anulación"), con la misma clave de registro original que se quiere anular.

En el registro de anulación se incluirá la propia huella (según las especificaciones dadas en el documento de huella de la sede electrónica de la AEAT) del registro de facturación. Como cualquier registro de facturación, el registro de anulación irá encadenado al registro de facturación inmediatamente anterior (sea de alta o de anulación), por orden cronológico de generación de registros de facturación en el SIF.

#### 9.2.2. Anulación, tras un rechazo previo del registro de facturación de anulación.

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ANULACIÓN POR RECHAZO** | Anulación (tras un rechazo previo) del registro de facturación cuando el registro de facturación que se quiere anular está registrado en la AEAT. | - No informar `<SinRegistroPrevio>` o informarlo con valor `N`<br>`<RechazoPrevio>=S` | - La clave única del registro de facturación debe existir previamente en la AEAT. La anulación previa del registro de facturación fue rechazada. | Anula el registro de facturación registrado dejando los nuevos datos. |

Cuando sea necesario subsanar la información de un registro de facturación de anulación que ha sido rechazado, se deberá generar un nuevo registro “de subsanación de anulación por rechazo”, con la misma clave de registro original que se quiere anular, ya con los datos correctos, que será remitido dentro de un nuevo fichero o mensaje de envío a la AEAT.

El registro original de anulación no se puede modificar, por lo que permanecerá inalterado.

En el nuevo registro de anulación subsanado se incluirá la propia huella (según las especificaciones dadas en el documento de huella de la sede electrónica de la AEAT) del registro de facturación. Como siempre, el encadenamiento debe ser con el registro de facturación inmediatamente anterior (sea de alta o de anulación), por orden cronológico de generación de registros de facturación en el SIF.

#### 9.2.3. Anulación cuando el registro de facturación que se quiere anular NO está registrado en la AEAT.

| Operación | Descripción | Operativa | Condiciones | Consecuencias |
| :--- | :--- | :--- | :--- | :--- |
| **ANULACIÓN SIN REGISTRO PREVIO** | ·Anulación del registro de facturación cuando el registro de facturacion que se quiere anular NO está registrado en la AEAT | · `<SinRegistroPrevio>=S`<br>· No informar `<RechazoPrevio>` o informarlo con valor `N` | ·La clave unica del registro de facturación no debe existir previamente en la AEAT. | Alta con estado anulado del registro de facturación con los nuevos datos |

Cuando sea necesario anular un registro de facturación, pero el registro de facturacion que se quiere anular NO está registrado en la AEAT, se deberá generar un nuevo registro de anulación sin resgistro previo, que será remitido dentro de un nuevo fichero o mensaje de envío a la AEAT.

Este sería el caso, por ejemplo, cuando el registro previo que se quiere anular no ha sido enviado a la AEAT por no ser un sistema que emite facturas verificables en ese momento. Otro ejemplo sería por haber sido rechazado el registro de alta (por contener errores no admisibles), pero finalmente se determina que se trata de una factura a anular (por darse las circunstancias que así lo permiten) y se remite directamente el correspondiente registro de anulación.

En el registro de anulación se incluirá la propia huella (según las especificaciones dadas en el documento de huella de la sede electrónica de la AEAT) del registro de facturación. Como cualquier registro de facturación, el registro de anulación irá encadenado al registro de facturación inmediatamente anterior (sea de alta o de anulación), por orden cronológico de generación de registros de facturación en el SIF.

---

### 9.3. Operativa habitual de remisión agrupada de registros de facturación.

#### 9.3.1. Ejemplo de mensaje XML que incluye tres registros de facturación (dos registros de facturación de alta y uno de anulación).
