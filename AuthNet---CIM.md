createCustomerProfileRequest
----------------------------

**XML Request Body :**




        <createCustomerProfileRequest xmlns="AnetApi/xml/v1/schema/AnetApiSchema.xsd">
        <merchantAuthentication>
        <name>7d7CsyS2yN</name>
        <transactionKey>47CCg4tB57z7vVF7</transactionKey>
        </merchantAuthentication>
        <profile>
        <merchantCustomerId>whatever</merchantCustomerId>
        <description>Description</description>
        <email>prasad_biplab@yahoo.com</email>
        <paymentProfiles>
            <customerType>individual</customerType>
            <payment>
               <creditCard>
                  <cardNumber>4007000000027</cardNumber>
                  <expirationDate>2018-05</expirationDate>
               </creditCard>
            </payment>
        </paymentProfiles>
        </profile>
        <validationMode>testMode</validationMode>
        </createCustomerProfileRequest>


Success Response:




      <data contentType="application/xml; charset=utf-8" contentLength="910">
    <![CDATA[﻿
    <?xml version="1.0" encoding="utf-8"?><createCustomerProfileResponse
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns="AnetApi/xml/v1/schema/AnetApiSchema.xsd"><messages><resultCode>Ok</resultCode><message><code>I00001</code><text>Successful.</text></message></messages><customerProfileId>37763968</customerProfileId><customerPaymentProfileIdList><numericString>34327969</numericString></customerPaymentProfileIdList><customerShippingAddressIdList /><validationDirectResponseList><string>1,1,1,(TESTMODE) This transaction has been approved.,000000,P,0,none,Test transaction for ValidateCustomerPaymentProfile.,1.00,CC,auth_only,whatever,,,,,,,,,,,prasad_biplab@yahoo.com,,,,,,,,,0.00,0.00,0.00,FALSE,none,65F539C6406092EB24FCD867A98F8BE6,,,,,,,,,,,,,XXXX0027,Visa,,,,,,,,,,,,,,,,</string></validationDirectResponseList></createCustomerProfileResponse>]]>
</data>

Error Response:




      <data contentType="application/xml; charset=utf-8" contentLength="838">
    <![CDATA[﻿
    <?xml version="1.0" encoding="utf-8"?><createCustomerProfileResponse
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns="AnetApi/xml/v1/schema/AnetApiSchema.xsd"><messages><resultCode>Error</resultCode><message><code>E00039</code><text>A duplicate record with ID 37763968 already exists.</text></message></messages><customerPaymentProfileIdList /><customerShippingAddressIdList /><validationDirectResponseList><string>1,1,1,(TESTMODE) This transaction has been approved.,000000,P,0,none,Test transaction for ValidateCustomerPaymentProfile.,1.00,CC,auth_only,whatever,,,,,,,,,,,prasad_biplab@yahoo.com,,,,,,,,,0.00,0.00,0.00,FALSE,none,65F539C6406092EB24FCD867A98F8BE6,,,,,,,,,,,,,XXXX0027,Visa,,,,,,,,,,,,,,,,</string></validationDirectResponseList></createCustomerProfileResponse>]]>
</data>

