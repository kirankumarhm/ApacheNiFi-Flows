# ApacheNiFi-Flows

# SOAP Web Service Integration with Apache NiFi

This document provides an overview and setup guide for the two Apache NiFi data pipelines designed to interact with public SOAP web services.

## 1. Number to Words Conversion Flow
This pipeline automates the process of generating a random number and converting it into English words using a public SOAP API.

### Pipeline Logic
**Flow Sequence:**
`GenerateFlowFile` $\rightarrow$ `UpdateAttribute` $\rightarrow$ `ReplaceText` $\rightarrow$ `InvokeHTTP` $\rightarrow$ `EvaluateXPath` $\rightarrow$ `LogAttribute`

### Processor Configuration
*   **GenerateFlowFile**: Acts as the trigger for the pipeline. The "Custom Text" is left empty [3].
*   **UpdateAttribute**: Generates a dynamic random number and assigns it to the attribute `random_num` using the expression `${random():mod(1000)}`.
*   **ReplaceText**: Wraps the `random_num` attribute into a SOAP XML Envelope [2].
    *   **Replacement Strategy**: Always Replace.
    *   **Evaluation Mode**: Entire Text.
*   **InvokeHTTP**: Sends the XML payload to the remote server.
    *   **URL**: `https://www.dataaccess.com/webservicesserver/NumberConversion.wso` [2].
    *   **Method**: `POST`.
    *   **Header**: `Content-Type` must be set to `text/xml; charset=utf-8`.
*   **EvaluateXPath**: Extracts the result from the XML response using the XPath `//*[local-name()='NumberToWordsResult']`.
*   **LogAttribute**: Logs the final converted word to the `nifi-app.log`.
    *   **Log Payload**: Set to `true`.

---

## 2. General SOAP Integration (Calculator & Country Info)
This flow demonstrates how to integrate with various SOAP services, such as the Calculator service and Country Information service.

### Integrated Services
*   **Calculator Service**: Used for operations such as `Divide` and `Multiply` [1].
    *   **Endpoint**: `http://www.dneonline.com/calculator.asmx` [1].
    *   **Requirement**: Uses a `POST` method with a `Content-Type` of `text/xml; charset=utf-8` and a specific `SOAPAction` header (e.g., `http://tempuri.org/Multiply`) [1].
*   **Country Info Service**: Used to retrieve country-specific data, such as the `CountryFlag` [1].
    *   **Endpoint**: `http://webservices.oorsprong.org/websamples.countryinfo/CountryInfoService.wso` [1].
    *   **Payload**: Requires a SOAP envelope specifying the `sCountryISOCode` (e.g., "US") [1].

### Implementation Notes
To implement these in NiFi, follow the same pattern as the NumberToWords flow:
1.  **Build Request**: Use `ReplaceText` to create the XML body specified in the Postman collection [1].
2.  **Invoke Request**: Use `InvokeHTTP` with the `POST` method and the appropriate `Content-Type` and `SOAPAction` headers [1].
3.  **Parse Response**: Use `EvaluateXPath` to extract the specific result tag from the SOAP response.
