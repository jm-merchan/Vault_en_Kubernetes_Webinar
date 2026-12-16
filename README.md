# Vault on Kubernetes Webinar

Este repositorio contiene notebooks prácticos para desplegar HashiCorp Vault en Kubernetes y recorrer patrones de integración reales: motores de secretos, autenticación, VSO, Agent Injector, CSI, PKI, ACME, Transit y Performance Replication.

## Requisitos

- Kubernetes local (recomendado: Minikube)
- Helm
- kubectl
- Vault CLI
- jq
- Jupyter Notebook / VS Code Notebooks
- Python 3.10+ con ipykernel
- JDK 17+ y Maven (opcional; demo Java local del notebook Transit)

## Inicio rápido

1. Clonar el repositorio:

```bash
git clone https://github.com/jm-merchan/Vault_en_Kubernetes_Webinar.git
cd Vault_en_Kubernetes_Webinar
```

2. Abrir los notebooks en VS Code o Jupyter.

3. Ejecutar en orden (se recomienda seguir la secuencia de abajo).

## Secuencia recomendada de notebooks

### 1) Base de plataforma

1. `1_Deploy_Vault_minikube.ipynb`
- Levanta entorno local y despliega Vault en Kubernetes.
- Inicialización/unseal y validaciones básicas.

### 2) Motores de secretos y autenticación

2. `2_Database_Secret_Engine.ipynb`
- Credenciales dinámicas para PostgreSQL.

3. `2_PKI_API_EST.ipynb`
- PKI root/intermedia, roles, emisión por API y laboratorio EST con HTTP Basic, autenticación TLS, labels y proxy.
- La revisión ejecutada y sus límites están documentados en `PKI_EST_SCEP_Validation_Report.md`; el notebook original se conserva sin modificar.

3b. `EST_Auth_Matrix_Validation.ipynb`
- Matriz real de 41 peticiones EST: enroll/reenroll con userpass compartido o individual, certificado compartido o propio, combinación Basic + certificado y controles negativos. Bash/curl/OpenSSL/jq, sin instalar nada.
- [Resultados y límites](PKI_EST_SCEP_Validation_Report.md#est-authentication-matrix-enrollment-and-re-enrollment): usuario compartido → una entidad; bootstrap con cert compartido → una entidad en altas; reenroll correcto con el certificado emitido a cada equipo → tres identidades adicionales, estables en las siguientes renovaciones. El rechazo usando el bootstrap en reenroll es solo un control negativo.
- Repetir: `bash scripts/test_est_auth_matrix.sh`. Cada ejecución añade uso histórico aunque limpie sus recursos. El notebook consulta la evidencia por defecto; ejecutar de nuevo requiere activar su celda de prueba.
- Repetición del ciclo correcto, sin Basic ni controles negativos: `bash scripts/test_est_auth_matrix.sh --cert-lifecycle`. Tres altas con bootstrap compartido → tres reenroll con los certificados emitidos → otros tres reenroll con los renovados. Resultado: 9/9 HTTP 200; incrementos de clientes +1, +3, +0. Ver [evidencia de la repetición](PKI_EST_SCEP_Validation_Report.md#correct-est-certificate-lifecycle-focused-repeat).

4. `2b_LDAP_Authentication.ipynb`
- Autenticación LDAP.

5. `2c_LDAP_Secret_Engine.ipynb`
- Secret Engine de LDAP (credenciales/roles).

6. `2d_MongoDB_Secret_Engine.ipynb`
- Credenciales dinámicas para MongoDB.

### 3) Integraciones Kubernetes

7. `3_VSO.ipynb`
- Vault Secrets Operator (VaultConnection, VaultAuth, VaultStaticSecret, VaultDynamicSecret, VaultPKISecret).

8. `4_Vault_Agent_injector.ipynb`
- Inyección de secretos con Vault Agent Injector.

9. `5_CSI_Provider.ipynb`
- Consumo de secretos por CSI provider.

10. `6_VSO_Protected_Secrets.ipynb`
- Protected Secrets (VSO + CSI) y control de acceso.

### 4) Certificados y ACME

11. `7_CertManager.ipynb`
- Integración de Vault PKI con cert-manager.

12. `8_ACME.ipynb`
- Flujo ACME con Vault (incluye ejemplo con Caddy).

12b. `SCEP_Intune_Validation.ipynb`
- Laboratorio independiente de Vault PKI SCEP con validación externa Microsoft Intune, batch tokens, GetCACerts, auditoría y contadores de Clients/PKI Only.
- Las pruebas de dispositivos requieren credenciales, perfiles y dispositivos Intune reales; no sustituye Intune por `static-challenge`.

12c. `SCEP_CLI_Validation.ipynb`
- Validación SCEP sin Intune con challenge compartido y renovación sin challenge mediante `cert` auth. Bash, OpenSSL, curl y jq; un auxiliar Go prepara/verifica PKCS#7.
- Ejecutar: `bash scripts/test_scep_shared_credential.sh`. Tres altas generaron tres clientes. Renovar con challenge añadió cero; pasar los tres equipos a un mount `cert` separado añadió tres entidades; repetir la renovación con `cert` añadió cero. Incluye controles negativos y prueba del autenticador utilizado en auditoría. Ver [informe](PKI_EST_SCEP_Validation_Report.md#scep-cert-auth-renewal-without-challenge).
- Para ejecutar solo el baseline de challenge: `SCEP_TEST_CERT_AUTH=false bash scripts/test_scep_shared_credential.sh`. Cada ejecución crea y elimina sus recursos aislados, pero conserva el uso histórico.
- Caso añadido: `bash scripts/test_scep_shared_credential.sh --cert-only`. Tres certificados individuales preaprovisionados por API, sin challenge desde la primera petición SCEP, seguidos de dos rondas de renovación: **+3, +0, +0 clientes**. Las nueve peticiones fueron `RenewalReq`, firmadas con el certificado anterior de cada equipo; un firmante no confiable fue rechazado. La ejecución añadió 13 certificados (CA, tres previos y nueve SCEP). Ver [resultado y tabla EST/SCEP](PKI_EST_SCEP_Validation_Report.md#scep-cert-only-from-the-first-request). El notebook permite consultar la evidencia sin repetir emisiones; la compilación Go usa solo dependencias ya presentes, sin instalar nada.

### 5) Casos avanzados

13. `9_Other_Use_Cases.ipynb`
- Casos empresariales: secretos estáticos complejos, credenciales, formatos específicos, etc.

14. `10_Transit.ipynb`
- Transit engine: cifrado/descifrado (CLI y curl), batch de 1000 operaciones, rotación de clave, rewrap y decrypt de ciphertexts `vault:vN:` de distintas versiones en un solo `batch_input`.
- Integridad AES-GCM: batch decrypt con ciphertext manipulado (versión inexistente y un carácter del payload); los ítems válidos siguen descifrando.
- Auth TLS (`cert`) con **batch token** (`hvb.…`, TTL 1m, `renewable=false`). El certificado de cliente lo emite `pki_int` del notebook 2.
- Cliente Python con [`hvac`](https://python-hvac.org/): guarda `auth.lease_duration` y se reautentica con el certificado antes de que expire el TTL.
- Cliente Java con [Spring Cloud Vault](https://docs.spring.io/spring-cloud-vault/reference/index.html) (`CERT`, `httpclient5`, keystore PKCS12). `LifecycleAwareSessionManager` solo hace `renew-self` si el token es renovable; con batch token esta demo re-loguea tras un **403**.
- Apps long-lived en Kubernetes (`transit-apps/`): imágenes `transit-python:demo` / `transit-java:demo` en el namespace `transit-apps`. En logs, un nuevo `LOGIN` / `NEW TOKEN` ~1 minuto después confirma la rotación.
- Celda de cleanup: namespace, imágenes, Transit, cert auth y policy. No toca el cluster de Vault ni el PKI.

15. `11_vault_pr.ipynb`
- Configuración de Performance Replication (PR).

16. `12_pr_tasks.ipynb`
- Tareas y validaciones sobre PR (primario/secundario, tokens y estado de replicación).

## Archivos auxiliares

- `postgres.yaml`, `mongodb_deploy.yaml`, `openldap_deployment.yml`: manifiestos de soporte.
- `local-pv.yaml`, `pv-claim.yaml`: almacenamiento persistente local.
- `transit-apps/`: apps Python (`hvac`) y Java (Spring Cloud Vault) más `k8s.yaml` del laboratorio Transit.
- `batch_*.json`, `tamper_*.json`, `ciphertext.txt`: se generan al ejecutar `10_Transit.ipynb` (están en `.gitignore`).

## Consejos de ejecución

- Ejecuta los notebooks en orden para evitar fallos por dependencias entre laboratorios.
- `10_Transit.ipynb` necesita `pki_int` del notebook 2 para emitir el certificado de cliente TLS.
- Si cambias de kernel y aparece error de ipykernel, reinstálalo en el intérprete activo.
- Evita guardar tokens reales en notebooks (GitHub Push Protection bloquea commits con secretos).

## Referencias

- Vault docs: https://developer.hashicorp.com/vault/docs
- Vault on Kubernetes: https://developer.hashicorp.com/vault/tutorials/kubernetes
- VSO: https://developer.hashicorp.com/vault/docs/platform/k8s/vso
- CSI Provider: https://developer.hashicorp.com/vault/docs/platform/k8s/csi
- Agent Injector: https://developer.hashicorp.com/vault/docs/platform/k8s/injector
- Transit: https://developer.hashicorp.com/vault/docs/secrets/transit
- Batch tokens: https://developer.hashicorp.com/vault/docs/concepts/tokens#batch-tokens
- cert-manager: https://cert-manager.io/docs/

## Licencia

Material educativo para el webinar de Vault en Kubernetes.
