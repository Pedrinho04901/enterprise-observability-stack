# Enterprise Observability Platform: OpenTelemetry Core 📊

[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-v0.94-0044BB?logo=opentelemetry&logoColor=white)](https://opentelemetry.io)
[![Grafana](https://img.shields.io/badge/Grafana-v10.4-F46800?logo=grafana&logoColor=white)](https://grafana.com)
[![Prometheus](https://img.shields.io/badge/Metrics-Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io)
[![Telemetry](https://img.shields.io/badge/Signals-Correlated-green)](#)

Este repositório provisiona uma **Plataforma Unificada de Observabilidade de Escala Enterprise**, utilizando puramente padrões abertos e independentes de fornecedor (*Vendor-Agnostic*). 

O coração da arquitetura é o **OpenTelemetry Collector**, que recebe telemetria via protocolo unificado **OTLP**, processa os sinais em lote (*batch*) e correlaciona nativamente as três vertentes da observabilidade moderna: **Métricas (Prometheus), Logs Estruturados (Loki) e Traces Distribuídos (Tempo)**.

---

## 🏗️ Fluxo de Engenharia de Telemetria



A telemetria evita silos de dados implementando uma esteira de processamento centralizada:

```text
[ Microserviço (App) ] ──( OTLP gRPC/HTTP )──► [ OpenTelemetry Collector ]
                                                      │
             ┌────────────────────────────────────────┼────────────────────────────────────────┐
             ▼                                        ▼                                        ▼
   [ Exporter: Prometheus ]                 [ Exporter: Loki ]                       [ Exporter: Tempo ]
     (Métricas de Carga)                      (Logs c/ TraceID)                       (Rastreio de Spans)
O Diferencial Corporativo (Correlação Estrita)
Diferente de implementações isoladas, o arquivo de provisionamento do Grafana (grafana-datasources.yaml) injeta automaticamente metadados de correlação baseados na especificação W3C Trace Context. Isso permite que o engenheiro navegue de forma transparente:

Métrica de Erro (Prometheus) ──► Identifica o pico.

Log do Erro (Loki) ──► Clica na linha do Log e obtém o TraceID associado.

Tracing Distribuído (Tempo) ──► Abre a árvore de chamadas do sistema e mapeia o milissegundo exato da falha na base de dados.

📂 Estrutura do Repositório
Plaintext
enterprise-observability-stack/
├── docker-compose.yml              # Orquestrador da infraestrutura de monitoramento e aplicação demo
├── otel-collector-config.yaml      # Pipeline central do OpenTelemetry (Receivers, Processors, Exporters)
├── tempo.yaml                      # Configuração do motor de Distributed Tracing de alta performance
├── loki.yaml                       # Configuração do motor de indexação e agregação de logs em massa
├── prometheus.yml                  # Configurações do target de coleta agendada (Scrape)
├── grafana-datasources.yaml        # Automação do provisionamento dos links de correlação de sinais
└── README.md                       # Documentação técnica da plataforma
🚀 Como Executar e Validar (Na sua Máquina Pessoal)
Certifique-se de estar com o Docker Desktop ativo em sua máquina pessoal e execute o guia:

1. Inicializar a Infraestrutura
Clone o seu repositório e ative os containers em segundo plano:

Bash
git clone [https://github.com/Pedrinho04901/enterprise-observability-stack.git](https://github.com/Pedrinho04901/enterprise-observability-stack.git)
cd enterprise-observability-stack
docker compose up -d
2. Simular Carga Transacional Real
Abra o navegador em http://localhost:8080. Navegue pelo e-commerce de testes, clique em produtos e adicione-os ao carrinho para forçar a geração de telemetria distribuída de alta volumetria.

3. Executar a Análise de Triagem no Grafana
Acesse o painel analítico em: http://localhost:3000

Autentique-se com as credenciais administrativas configuradas via código:

Usuário: admin

Senha: vault-root-admin

Acesse a aba Explore e selecione o banco de logs Loki.

Expanda um log qualquer da aplicação e clique no botão azul TraceID derivado automaticamente via regex de contexto.

Analise o fluxo do Trace distribuído e a árvore de chamadas paralela injetada via Grafana Tempo.

🔒 Benefícios Arquiteturais Comprovados
Desacoplamento de Vendor (Zero Lock-in): A substituição de provedores de nuvem ou ferramentas analíticas (ex: migrar de ferramentas locais para soluções SaaS) exige apenas a alteração dos exporters no arquivo do OpenTelemetry, mantendo a aplicação intocada.

Otimização de Recursos: O processador batch unificado reduz a sobrecarga de rede do servidor acumulando métricas antes do despacho.

MTTR Reduzido (Mean Time to Resolution): A fusão contextual de logs e rastreamentos reduz o tempo de descoberta de incidentes em sistemas distribuídos complexos.

Mantido com foco em SRE e Enterprise Observability de Alta Escala.