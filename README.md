# Optimal Setpoint Computation Service

## Services Functional Specifications

### General Information and Purpose
**Service Name/Title:** Optimal Setpoint Computation  
**Description and Purpose:** Compute optimal setpoints to dispatch within the Energy Community  
**Owner/Contact Information:** Mattia Alfieri (Apio) <m.alfieri@apio.cc>  

---

### Functional Requirements
1. Optimal Setpoint Computation: The system should generate optimal setpoints to dispatch among the DERs available in the energy community.  
2. Historical Data Processing: The system should be able to pre-process, normalize and filter data.  
3. User Authentication and Authorization: The system should be able to protect resources and functionalities with authorization and authentication.  
4. Audit Logging: The system should track configuration modifications.  

---

### Non-Functional Requirements
- **Performance:**  
  - Setpoint computation should be quick enough to allow DERs to apply the required setpoint in time.  

- **Reliability and Availability:**  
  - The system should provide high availability (targeting 99%) and failover mechanisms.  

- **Security (authentication, authorization, data encryption, data privacy):**  
  - Authentication: Use Token-based auth for both interactive and non-interactive auth methods.  
  - Authorization: Use RBAC.  
  - Encryption: Both data at rest and in motion should be encrypted.  

- **Privacy:**  
  - The system should be compliant with data privacy regulations.  

---

### Service Interfaces
Resources are modelled after a REST paradigm. Below are the main endpoints (a more complete OpenAPI specification is available, including parameters, status codes, payloads, and responses).  

| Method | Path | Description |
|--------|------|-------------|
| **GET** | `/projects/{projectId}/flexibilityRequests` | List flexibility requests (generated manually or by the service itself). |
| **GET** | `/projects/{projectId}/flexibilityRequests/{uuid}` | Retrieve a specific flexibility request. |
| **POST** | `/projects/{projectId}/flexibilityRequests` | Programmatically create a new flexibility request. |  

---

### Data Model

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Generated schema for Root",
  "type": "object",
  "properties": {
    "uuid": { "type": "string" },
    "projectId": { "type": "string" },
    "type": { "type": "string" },
    "pod": { "type": "string" },
    "dataTime": { "type": "string" },
    "startTime": { "type": "string" },
    "sessionType": { "type": "string" },
    "interval": { "type": "number" },
    "setpoints": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "index": { "type": "number" },
          "PUp": { "type": "number" },
          "PDown": { "type": "number" },
          "QUp": { "type": "number" },
          "QDown": { "type": "number" }
        },
        "required": ["index", "PUp", "PDown", "QUp", "QDown"]
      }
    },
    "marketOutcomeId": { "type": "string" },
    "baselineId": { "type": "string" },
    "status": { "type": "string" },
    "createdAt": { "type": "string" },
    "updatedAt": { "type": "string" }
  },
  "required": [
    "uuid",
    "projectId",
    "type",
    "pod",
    "dataTime",
    "startTime",
    "sessionType",
    "interval",
    "setpoints",
    "marketOutcomeId",
    "baselineId",
    "status"
  ]
}
```

---

### Integration and Dependencies
- **External dependencies:** N/A  
- **System dependencies:**  
  - IoT Platform: The service is dependent on Device Data and Timeseries API.  
  - Databases, libraries, frameworks, and other internal tools.  
- **Third-party integrations:**  
- **HEDGE-IOT Edge Devices/interfaces and cloud services integration.**  
- **Integration with the App Store:** API-related integration constraints.  
- **Integration with the data space:** TBD.  

---

### Security and Privacy
- **Data Sensitivity:** TBD.  
- **Access Control:** Usage of the APIs or of the Frontend requires authentication. Authenticated users may have access to a subset of features depending on the role assigned to them and the permissions assigned to the role.  
- **Audit Logs:** User actions that modify the system trigger audit log collection.  

---

### Performance Considerations
- **Stress Testing:** Stress tests are performed periodically.  
- **Response Times:** Response times are monitored (see 1.9).  

---

### Deployment and Environment
- **Configuration:** Environment-specific settings.  
- **CI/CD:** The service is deployed through a Continuous Integration / Continuous Deployment pipeline with the following stages and steps:  
  - **Test Stage:**  
    - Audit: Check for known vulnerabilities at application and container level.  
    - Lint: Check for linting errors.  
    - Test: Run test suite.  
  - **Build Stage:**  
    - Build Container image.  
    - Publish Container image to given registry.  

- **Monitoring and Logging:**  
  - The service is instrumented with Prometheus Metrics for tracking vitals (resource consumption, application-specific metrics).  
  - The service is instrumented with a JSON logger.  
  - The service is instrumented with OpenTelemetry-compatible traces.  

---

### Testing and Validation
- All commits are checked against a test suite.  
