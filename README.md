# SOAP CXF Service

A Java 17 SOAP Web Service built with **Apache CXF 4.0.3**, **JAX-WS / JAXB (Jakarta)**, embedded **Jetty**, and **WS-Security (UsernameToken)**.

## Tech Stack

- Java 17 & Maven
- Apache CXF (`cxf-rt-frontend-jaxws`, `cxf-rt-transports-http-jetty`, `cxf-rt-ws-security`)
- Jakarta XML Binding (JAXB)

## Project Structure

- `com.acme.cxf.api.HelloService` — SOAP service interface (`SayHello`, `FindPerson`)
- `com.acme.cxf.impl.HelloServiceImpl` — Service implementation
- `com.acme.cxf.model.Person` — JAXB-annotated data model (`id`, `name`, `age`)
- `com.acme.cxf.Server` — Standard SOAP server (`http://localhost:8080/services/hello`)
- `com.acme.cxf.SecureServer` — WS-Security (`UsernameToken`) server (`http://localhost:8080/services/hello-secure`)
- `com.acme.cxf.security.UTPasswordCallback` — Callback handler validating credentials (`student` / `secret123`)
- `com.acme.cxf.client.ClientDemo` — Java JAX-WS client demo

## Running the Project

1. **Build the project:**
   ```bash
   mvn clean compile
   ```
2. **Start the standard server:** run `com.acme.cxf.Server`
   - Endpoint: `http://localhost:8080/services/hello`
   - WSDL: `http://localhost:8080/services/hello?wsdl`
3. **Start the secured server:** run `com.acme.cxf.SecureServer`
   - Endpoint: `http://localhost:8080/services/hello-secure`
   - WSDL: `http://localhost:8080/services/hello-secure?wsdl`
   - WS-Security credentials: `student` / `secret123` (`PasswordText`)
4. **Run the Java client (optional):** run `com.acme.cxf.client.ClientDemo` while `Server` is active.

## Screenshots & Tests

### 1. Server Startup
Launching `Server` publishes the `HelloService` endpoint on Jetty.

![Server Launch](images/serveur_launch.png)

### 2. Generated WSDL Contract
Inspecting the service contract at `http://localhost:8080/services/hello?wsdl`.

![WSDL Contract](images/result_contrat.png)

### 3. `SayHello` SOAP Request (SoapUI)
Calling `SayHello` with `<name>Youssef</name>` returns `Bonjour, Youssef`.

![SayHello Request](images/say_hello_req.png)

### 4. `FindPerson` SOAP Request (SoapUI)
Calling `FindPerson` with `<id>1</id>` returns `Ada Lovelace` (age `36`).

![FindPerson Request](images/find_person_req.png)

### 5. Secured Endpoint with WS-Security (SoapUI)
Calling `http://localhost:8080/services/hello-secure` with a `wsse:UsernameToken` header (`student`) succeeds and returns `Bonjour, Youssef`.

![Secure Server Request](images/serveur_secure_find_req_1.png)
