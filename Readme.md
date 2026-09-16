# ELK Stack en Kubernetes

Este proyecto despliega un stack ELK (Elasticsearch, Logstash y Kibana) sobre Kubernetes para centralizar, procesar y visualizar logs de un clúster. Además, incluye Filebeat como agente de recolección de logs desde nodos y contenedores.

## Descripción general

La arquitectura implementada es la siguiente:

- Filebeat: recolecta logs desde los contenedores y nodos del cluster.
- Logstash: recibe eventos de Filebeat en el puerto 5044 y los envía a Elasticsearch.
- Elasticsearch: almacena e indexa los eventos.
- Kibana: ofrece la interfaz web para consultar, analizar y visualizar los datos.

Flujo principal:

Filebeat -> Logstash -> Elasticsearch -> Kibana

## Estructura del proyecto

```text
ELK-Stack/
├── elasticsearch/
│   ├── statefulset.yml
│   └── svc.yml
├── filebeat/
│   ├── clusterRole.yaml
│   ├── clusterRolebinding.yaml
│   ├── configmap.yaml
│   ├── Daemonset.yaml
│   └── serviceAccount.yml
├── kibana/
│   ├── certificate.yml
│   ├── deployment.yml
│   ├── ingress.yml
│   └── svc.yml
├── logstash/
│   ├── configmap.yml
│   ├── deployment.yml
│   └── service.yml
├── Readme.md
└── .git/
```

## Componentes

### 1. Elasticsearch

- Tipo: StatefulSet
- Namespace: `elk`
- Imagen: `docker.elastic.co/elasticsearch/elasticsearch:8.17.0`
- Configuración principal:
  - `discovery.type: single-node`
  - `xpack.security.enabled: true`
  - `ELASTIC_USERNAME` y `ELASTIC_PASSWORD` obtenidos desde un Secret
  - Persistencia con `volumeClaimTemplates` de 30Gi
- Puerto principal: `9200`

Es una instalación de desarrollo/single-node, ideal para entornos de prueba o pequeños despliegues. Para producción se recomienda ampliar a un cluster multi-node y ajustar recursos y tolerancias.

### 2. Logstash

- Tipo: Deployment
- Namespace: `elk`
- Imagen: `docker.elastic.co/logstash/logstash:8.17.0`
- Entrada: `beats` en puerto `5044`
- Salida: Elasticsearch vía `http://elasticsearch.elk.svc.cluster.local:9200`
- Se usa un ConfigMap para la configuración de pipeline (`logstash.conf`)

### 3. Filebeat

- Tipo: DaemonSet
- Namespace: `elk`
- Imagen: `docker.elastic.co/beats/filebeat:8.17.0`
- Configuración:
  - Recolecta logs de contenedores y archivos de `/var/log`
  - Se integra con metadata de Kubernetes
  - Envía los eventos a Logstash por `logstash.elk.svc.cluster.local:5044`
- Requiere RBAC para leer namespaces, pods y nodos

### 4. Kibana

- Tipo: Deployment
- Namespace: `elk`
- Imagen: `docker.elastic.co/kibana/kibana:8.17.0`
- Conexión a Elasticsearch mediante `ELASTICSEARCH_HOSTS`
- Configura el usuario `kibana_system` mediante initContainer
- Puerto: `5601`
- Se expone con Service e Ingress opcional

## Requisitos previos

Antes de desplegar este stack, asegúrate de tener:

- Un cluster Kubernetes funcional
- `kubectl` configurado y autenticado
- Un namespace llamado `elk`
- Un Ingress Controller instalado si vas a usar el archivo `ingress.yml`
- Un Secret llamado `elk-credentials` con los siguientes datos:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: elk-credentials
  namespace: elk
stringData:
  elastic-username: "elastic"
  elastic-password: "<tu-password>"
  kibana-system-username: "kibana_system"
  kibana-system-password: "<password-kibana-system>"
  xpack-encryptedsavedobjects-encryptionkey: "<clave-128-bit>"
  xpack-reporting-encryptionkey: "<clave-128-bit>"
  xpack-security-encryptionkey: "<clave-128-bit>"
```

> Ajusta los valores según tus necesidades de seguridad. En producción, evita valores por defecto y usa un gestor seguro de secretos.

## Puertos y accesos

| Servicio | Puerto | Descripción |
| --- | --- | --- |
| Elasticsearch | 9200 | API REST y búsqueda |
| Elasticsearch inter-node | 9300 | Comunicación interna del cluster |
| Logstash | 5044 | Recepción de eventos de Beats |
| Kibana | 5601 | Interfaz web |

## Despliegue recomendado

1. Crear el namespace:

```bash
kubectl create namespace elk
```

2. Crear el Secret con las credenciales:

```bash
kubectl apply -f <secret-file>.yaml
```

3. Aplicar los permisos de Filebeat:

```bash
kubectl apply -f filebeat/clusterRole.yaml
kubectl apply -f filebeat/clusterRolebinding.yaml
kubectl apply -f filebeat/serviceAccount.yml
```

4. Crear la configuración de Filebeat:

```bash
kubectl apply -f filebeat/configmap.yaml
```

5. Desplegar Elasticsearch:

```bash
kubectl apply -f elasticsearch/statefulset.yml
kubectl apply -f elasticsearch/svc.yml
```

6. Desplegar Logstash:

```bash
kubectl apply -f logstash/configmap.yml
kubectl apply -f logstash/deployment.yml
kubectl apply -f logstash/service.yml
```

7. Desplegar Filebeat:

```bash
kubectl apply -f filebeat/Daemonset.yaml
```

8. Desplegar Kibana:

```bash
kubectl apply -f kibana/deployment.yml
kubectl apply -f kibana/svc.yml
kubectl apply -f kibana/ingress.yml
```

## Verificación del estado

Comprueba que todos los pods estén en estado Ready:

```bash
kubectl get pods -n elk
kubectl get svc -n elk
kubectl get ingress -n elk
```

También puedes verificar Elasticsearch:

```bash
kubectl port-forward -n elk svc/elasticsearch 9200:9200
curl -u "${ELASTIC_USERNAME}:${ELASTIC_PASSWORD}" http://localhost:9200/_cluster/health
```

Y acceder a Kibana en el puerto 5601 o a través del Ingress configurado.

## Observaciones importantes

- Este despliegue está pensado para entornos de laboratorio o desarrollo, ya que Elasticsearch usa configuración `single-node`.
- Para producción se recomienda:
  - activar alta disponibilidad con varios nodos
  - configurar TLS y certificados adecuados
  - ajustar recursos CPU y memoria según el tamaño del clúster
  - revisar `ingress.yml` para definir el dominio real y el secreto TLS
- La salida de Logstash está configurada con un índice vacío y una acción `create`; se recomienda definir índices y pipelines según el caso de uso real.

## Uso típico

Una vez desplegado el stack, se recomienda:

- revisar índices en Elasticsearch
- crear dashboards en Kibana
- ajustar Filebeat para filtrar tipos de logs relevantes
- definir pipelines y parsers en Logstash según el formato de los logs

## Conclusión

Este proyecto sirve como base para un stack ELK en Kubernetes con recolección de logs desde el entorno y visualización centralizada. Es una base sólida para pruebas, trazabilidad operativa y monitoreo en clústeres Kubernetes.
