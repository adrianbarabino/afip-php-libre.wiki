
## Acceso a los métodos de Consulta de Inscripción

Los métodos de este Web Service se encuentran disponibles en `$afip->RegisterInscriptionProof`


La especificación de este Web Service se encuentra disponible en http://www.afip.gob.ar/ws/ws_sr_constancia_inscripcion/manual_ws_sr_constancia_inscripcion_v1.0.pdf

### Métodos disponibles
1. [Obtener datos del contribuyente *(getPersona)*](#obtener-datos-del-contribuyente)
2. [Obtener estado del servidor](#obtener-estado-del-servidor)
3. [Obtener la condición de iva del contribuyente](#obtener-la-condición-de-iva-del-contribuyente)

#### Obtener datos del contribuyente
Debemos utilizar el metodo `GetTaxpayerDetails` pasando como parámetro el documento identificador del contribuyente, por ej. el CUIT. Nos devolvera un objeto con los detalles o `null` en caso de no existir en el padrón

````php
$taxpayer_details = $afip->RegisterInscriptionProof->GetTaxpayerDetails(20111111111) //Devuelve los datos del contribuyente correspondiente al identificador 20111111111
````
Para mas información acerca de este método ver el item 3.2 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_constancia_inscripcion/manual_ws_sr_constancia_inscripcion_v1.0.pdf)

#### Obtener estado del servidor
Para esto utilizaremos el método `GetServerStatus`
````php
$server_status = $afip->RegisterInscriptionProof->GetServerStatus();

echo 'Este es el estado del servidor:';
echo '<pre>';
print_r($server_status);
echo '</pre>';
````
Para mas información acerca de este método ver el item 3.1 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_constancia_inscripcion/manual_ws_sr_constancia_inscripcion_v1.0.pdf)


#### Obtener condición de IVA del Contribuyente
Debemos utilizar el metodo `GetTaxpayerType` pasando como parámetro el documento identificador del contribuyente, por ej. el CUIT. Nos devolvera un string con la condición: Iva Exento, Responsable Inscripto, Responsable Monotributo o Consumidor Final.

````php
$taxpayer_type = $afip->RegisterInscriptionProof->GetTaxpayerType(20111111111) //Devuelve los datos del contribuyente correspondiente al identificador 20111111111
````
