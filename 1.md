# Part 1. Foundations
Basics fundamentals of API security.

## 1. What is API security?
This chapter covers how to define what security means for an API and how to identify threats.
It also introduces the main security mechanisms used in protecting an API.

API security lies at the intersection of three security areas:
* **Information security** - protection of information over its full lifecycle.
    - define your security goals and identify threats
    - protect your APIs using access control techniques
    - secure information using applied cryptography.
* **Network security** - protection of data flowing over network and prevent unauthorized access to the network itself.
    - basic infrastructure used to protect API in internet(firewalls, load balancer, reverse proxy and etc.)
    - use secure communication protocols as HTTPS to protect data transmitted to API
* **Application security** - software system are designed and build to withstand attacks and misuse.
    - secure code techniques
    - common software security vulnerabilities
    - how to store and manage system and user credentials used to access your API

Typical API deployment:
1. **Firewall** - block unwanted network traffic.
2. **Load balancer** - distributes requests between servers.
3. **Reverse proxy** - perform more complex routing, take care of expensive operations such as handing TLS encryption or validating authentication credentials.
4. API server (or database).

Aspects that should be considered when designing a secure API:
* The **assets** should be protected(including data, resources and physical devices).
* Which **security goals** are important.
* The **mechanisms** that are available to achieve those goals.
* The **environment** in which the API is to operate, and the threats that exist in that environment.

Security goals:
* **Confidentiality** - information can only be read by its intended audience.
* **Integrity** - preventing unauthorized creation, modification or destruction of information.
* **Availability** - legitimate users can access API when they need to and are not prevented from doing so.

For API is important to do threat modeling.
**Threat modeling** - is the process of systematically identifying threats to a software system, so they can be recorded, tracked and mitigated.

General process of threat modeling:
1. Draw a system diagram showing the main logical components of API.
2. Identify trust boundaries between parts of system(everything within a trust boundary is controlled and maneged by the same owner, such as private data center and etc.).
3. Add arrows to show how data flows between the various parts of the system.
4. Examine each component and data flows in the system and try to identify threats that might undermine your security goals in each case.
5. Records threats to ensure they are tracked and managed.

**STRIDE** methodology (classes of threat):
* **S**poofing - preventing to be somebody else.
* **T**ampering - altering data that you're not supposed to alter.
* **R**epudiation - denying that you did something that you really did to.
* **I**nformation disclosure - revealing information that should be kept private.
* **D**enial of service - preventing others from accessing information and services.
* **E**levation of privilege - gaining access to functionality you're not supposed to have access to.

Security mechanisms:
* **Encryption** - protect data outside an API.
* **Authentication** -  check if user say true information, to prove his identity.
* **Access control** (authorization) - identify what users can do in app.
* **Audit logging** - record all operations.
* **Rate-limiting** - prevent using all the resources for the one user (DOS).
