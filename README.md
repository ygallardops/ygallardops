<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Yerson Gallardo. Automatización y mejora de procesos, gestión documental en salud y cloud en AWS y Azure. Trujillo, Perú." src="assets/banner-light.svg" width="100%">
</picture>

<br>

Trabajo en la Unidad de Registros Médicos de un hospital de EsSalud, en Trujillo, en gestión documental y mejora de procesos. Antes operé infraestructura en AWS, Azure y servidores on-premises durante más de dos años en NTT DATA, y antes de eso hice desarrollo backend con .NET.

> **Entender el proceso desde dentro cambia qué automatización tiene sentido proponer.**

[![Web](assets/badges/yersongallardo-com.svg)](https://yersongallardo.com)
[![Proyectos](assets/badges/casos-de-estudio.svg)](https://yersongallardo.com/proyectos/)
[![Correo](assets/badges/contacto-yersongallardo-com.svg)](mailto:contacto@yersongallardo.com)
[![LinkedIn](assets/badges/linkedin.svg)](https://www.linkedin.com/in/yrgg96/)

## Proyecto destacado

### [Conoce a tu Enfermera(o)](https://github.com/ygallardops/conoce-tu-enfermero-demo)

Prototipo de consulta pública de colegiatura que responde sin pedir identificación y sin guardar quién consultó, sobre un plan gratuito y sin infraestructura permanente. El reto: que la consulta sea útil para una persona e inútil para quien quiera copiar el padrón completo.

- **Sin datos del consultante:** no hay registro, login ni DNI. Lo que no se recolecta no se puede filtrar.
- **Proyección pública aislada:** la web solo lee una copia mínima del padrón; nunca llega al sistema de origen.
- **Controles anti-extracción sin servidores:** coincidencia exacta, máximo cinco resultados, Turnstile y límite de consultas por IP en el borde de Cloudflare.
- **Cadena de verificación bloqueante:** CodeQL, Dependency Review y Dependabot en cada cambio, y OWASP ZAP cada semana.

![Cloudflare Workers](assets/badges/cloudflare-workers-light.svg)
![D1](assets/badges/d1-light.svg)
![Turnstile](assets/badges/turnstile-light.svg)
![TypeScript](assets/badges/typescript-light.svg)
![React 19](assets/badges/react-19-light.svg)
![OpenAPI](assets/badges/openapi-light.svg)

[![Ver la demo](assets/badges/ver-la-demo-cta.svg)](https://enfermeros-demo.yersongallardo.com/)
[![Caso de estudio](assets/badges/caso-de-estudio-cta.svg)](https://yersongallardo.com/proyectos/conoce-tu-enfermero/)
[![Contrato OpenAPI](assets/badges/contrato-openapi-cta.svg)](https://github.com/ygallardops/conoce-tu-enfermero-demo/blob/main/openapi/consulta-api.yaml)

<sub>Datos sintéticos. Proyecto personal, sin relación con el Colegio de Enfermeros del Perú.</sub>

## Automatización documental

Herramientas hechas con Google Apps Script, casi todas sobre Google Sheets, sin instalar software.

| Repositorio | Qué hace | Estado |
| --- | --- | --- |
| [**seguimiento-copias-hc**](https://github.com/ygallardops/seguimiento-copias-hc) | Sigue cada solicitud de copia de historia clínica hasta el envío al solicitante: plazo en días hábiles, estado del trámite y tiempo por etapa del armado, siempre por equipo y nunca por persona. | [Última versión](https://github.com/ygallardops/seguimiento-copias-hc/releases/latest) · [Caso de estudio](https://yersongallardo.com/proyectos/seguimiento-copias-hc/) |
| [**control-papel-bond**](https://github.com/ygallardops/control-papel-bond) | Controla el ingreso y la salida de papel bond A4 con cargo firmado: registra cada movimiento, mantiene el stock y numera las entregas en una planilla para la firma. | [Última versión](https://github.com/ygallardops/control-papel-bond/releases/latest) · [Caso de estudio](https://yersongallardo.com/proyectos/control-papel-bond/) |
| [**donde-esta-la-historia**](https://github.com/ygallardops/donde-esta-la-historia) | Apoya el control de préstamos de historias clínicas físicas según la NTS N.° 139-MINSA/2018/DGAIN: salida, devolución, fecha límite y cargo. Guarda solo el número de historia. | En desarrollo. No debe usarse con datos reales sin la aprobación formal de la IPRESS. |
| [**control-brazaletes**](https://github.com/ygallardops/control-brazaletes) | Controla el ingreso y la salida de brazaletes de identificación de pacientes: registra cada ingreso desde Farmacia y cada entrega, mantiene el stock en rollos y avisa cuando llega al mínimo. | [Última versión](https://github.com/ygallardops/control-brazaletes/releases/latest) · [Caso de estudio](https://yersongallardo.com/proyectos/control-brazaletes/) |
| [**registro-certificados-defuncion**](https://github.com/ygallardops/registro-certificados-defuncion) | Registra los certificados de defunción que llegan al archivo clínico y los envíos de sus copias escaneadas por correo institucional, con código único. | [Última versión](https://github.com/ygallardops/registro-certificados-defuncion/releases/latest) · [Caso de estudio](https://yersongallardo.com/proyectos/registro-certificados-defuncion/) |
| [**firma-correo-institucional**](https://github.com/ygallardops/firma-correo-institucional) | Aplicación web para que cada persona configure su firma de Gmail con el formato institucional, sin copiar y pegar HTML ni subir imágenes. | [Última versión](https://github.com/ygallardops/firma-correo-institucional/releases/latest) · [Caso de estudio](https://yersongallardo.com/proyectos/firma-correo-institucional/) |

Las uso en mi trabajo en el hospital, salvo donde-esta-la-historia, que todavía no está en uso. Son proyectos propios: ninguna es un desarrollo oficial de una institución. Los datos reales quedan en hojas de la cuenta institucional, con acceso restringido al personal; los repositorios solo contienen el código, y sus capturas usan datos ficticios.

## Apuntes y laboratorios

No son entregables profesionales: son notas de estudio y prácticas que mantengo en público.

| Repositorio | Qué contiene |
| --- | --- |
| [**devops-notes**](https://github.com/ygallardops/devops-notes) | Apuntes de infraestructura, algunos de mi trabajo en soporte y otros de mis propios proyectos: diagnóstico de pods en AKS, roles de Ansible, automatización en Python y Bash, y GitHub Pages con dominio propio. [Leer en línea](https://notas.yersongallardo.com/) |
| [**ansible-playbooks**](https://github.com/ygallardops/ansible-playbooks) | Playbooks de práctica para configurar servidores Linux, instalar Docker y aplicar hardening básico. |
| [**ops-automation**](https://github.com/ygallardops/ops-automation) | Ejercicios de automatización operativa en Python y Bash, con pruebas y CI. |

## Trayectoria

- **Hoy:** Digitador Asistencial en la Unidad de Registros Médicos del Hospital de Alta Complejidad Virgen de la Puerta - EsSalud.
- **NTT DATA, más de dos años:** operación de infraestructura en AWS, Azure y on-premises. Pasé del soporte de primer nivel al de segundo nivel.
- **Antes:** soporte de aplicaciones y desarrollo backend con .NET y SQL Server para empresas del Grupo Romero.
- **Formación:** bachiller en Ingeniería de Sistemas Computacionales (UPN) y profesional técnico en Computación e Informática (Cibertec).

## Herramientas

**Cloud** &nbsp;
![AWS](assets/badges/aws.svg)
![Azure](assets/badges/azure.svg)
![Cloudflare](assets/badges/cloudflare.svg)

**Desarrollo** &nbsp;
![.NET](assets/badges/net-core.svg)
![SQL Server](assets/badges/sql-server.svg)
![TypeScript](assets/badges/typescript.svg)
![Python](assets/badges/python.svg)

**Automatización** &nbsp;
![Bash](assets/badges/bash.svg)
![PowerShell](assets/badges/powershell.svg)
![Terraform](assets/badges/terraform.svg)
![Ansible](assets/badges/ansible.svg)
![GitHub Actions](assets/badges/github-actions.svg)
![Google Apps Script](assets/badges/google-apps-script.svg)

**Salud** &nbsp;
![ESSI](assets/badges/essi.svg)
![SGD](assets/badges/sgd.svg)
![HIS MINSA](assets/badges/his-minsa.svg)
![SISCAP](assets/badges/siscap.svg)

<details>
<summary><b>Ver el detalle de servicios y funciones</b></summary>
<br>

**Cloud y operación:** soporte de primer y segundo nivel en AWS (EC2, S3, RDS, Lambda, DynamoDB, Route 53, Elastic Beanstalk, CloudFormation) y Azure (App Service, Azure SQL, Storage, AKS, API Management, Entra ID). Monitoreo con CloudWatch, Azure Monitor y New Relic.

**Desarrollo:** servicios backend con .NET Core y SQL Server, y APIs sobre API Gateway, Cognito y Lambda. Python, Bash y PowerShell para tareas operativas.

**Gestión de información:** historias clínicas y documentación asistencial, registro y consolidación en HIS MINSA y SISCAP, y elaboración de reportes.

</details>

## Certificaciones

![OCI 2025 Foundations](assets/badges/oracle-oci-2025-foundations-associate.svg)
![AZ-900](assets/badges/microsoft-azure-fundamentals-az-900.svg)
![Scrum Fundamentals](assets/badges/scrumstudy-scrum-fundamentals-sfc.svg)

## Cómo está hecho este perfil

<details>
<summary><b>Ver el diagrama de arquitectura</b></summary>
<br>

[![Partes del perfil de GitHub y sitios que enlaza](docs/arquitectura/1-uso-del-perfil.png)](docs/arquitectura/1-uso-del-perfil.png)

| Diagrama | Qué responde |
| --- | --- |
| [Uso del perfil](docs/arquitectura/1-uso-del-perfil.png) | Qué partes tiene y qué ocurre al visitarlo (C4, contenedores). Se edita en [`arquitectura.drawio`](docs/arquitectura/arquitectura.drawio). |

</details>
