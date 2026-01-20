# CriblCoffee Security & AI Analytics Pack
----

This Pack enables security and operations teams to process, analyze, and enrich logs from enterprise security tools, cloud infrastructure, and AI/ML platforms in a unified pipeline.

The CriblCoffee-SecPack provides intelligent routing for multi-source security data (CrowdStrike, Okta, AWS), comprehensive AI conversation analytics with cost tracking across 20+ LLM models, and real-time metrics aggregation for dashboards and alerting.

## About this Pack

Here are some of the benefits this Pack provides:

* **Multi-Source Security Routing** - Automatically routes logs from CrowdStrike, Okta, AWS GuardDuty, CloudTrail, and Azure Security based on `dataSource` field.
* **AI/ML Cost Analytics** - Tracks token usage and calculates costs across models including `gpt-4`, `claude-opus`, `llama2`, `mixtral`, and 16+ others with hourly/daily/monthly projections.
* **Conversation Intelligence** - Enriches AI chat logs with sentiment analysis, intent categorization, quality scoring (A-D grades), and outcome prediction.
* **Real-Time Alerting** - Generates alerts for high-cost API calls, urgent slow responses, and negative user experiences.
* **Metrics Aggregation** - Publishes `avg_request_time` and model performance metrics with 60-second windowed aggregation.
* **JSON Processing** - Automatically extracts and flattens nested JSON from security and observability sources.

## Data Sources Supported

| Source | Filter Condition | Description |
|--------|-----------------|-------------|
| CrowdStrike | `dataSource == "crowdstrike"` or `"falcon"` | Endpoint protection logs |
| Okta | `dataSource == "okta_logs"` | Identity & access management |
| AWS | `dataSource == "aws_logs"`, `"aws_cloudtrail"`, or `"aws_guardduty"` | Cloud security and audit logs |
| Azure SecOps | `__inputId == 'http_raw:inputsecops'` | Security operations via HTTP |
| AI Chat Logs | `dataSource == "ai_chatlogs"` | LLM conversation data |
| Jenkins/Deployment | `dataSource == "jenkins"` or `"appmonitoring"` | CI/CD pipeline logs |

## Routes

This Pack includes 13 routes:

| Route | Pipeline | Purpose |
|-------|----------|---------|
| `crowd_logs` | jsonflatten | Process CrowdStrike endpoint security logs |
| `okta_logs` | jsonflatten | Parse Okta identity logs |
| `aws_logs` | jsonflatten | Handle AWS security and audit logs |
| `deploymentlogs` | passthru | Route Jenkins & deployment logs |
| `ai-logging-fromendpoints` | passthru | Endpoint AI logging |
| `ai-businesschats` | passthru | Route AI chat logs |
| `ai-businesschats-enrichment` | ai-enrichment-pipeline | Enrich with analytics and cost tracking |
| `ai-businesschats-parsed` | ai-businesschats-parsing | Parse JSON chat logs |
| `cleanupchats` | dropnoemails | Filter non-email chat events |
| `appsecurity-guarddisabled` | passthru | Guard feature disabled path |
| `appsecurity-guardenabled` | passthru | Guard feature enabled path |
| `model-metrics-lake` | model_metrics_parse | Aggregate AI metrics |
| `secopspipeline` | secops-pipeline | Security ops HTTP endpoint |

## Pipelines

### ai-enrichment-pipeline
Comprehensive AI conversation analytics including:
- Token estimation and cost calculation per model
- Quality scoring with A-D grades
- Sentiment analysis with urgency detection
- Intent categorization (support, sales, technical, billing, complaint, inquiry, feedback, other)
- Language detection (English, Spanish, French, German, Portuguese, Italian, Dutch, Japanese)
- ROI analysis comparing estimated value vs. cost

**Enrichment Fields Added:**
- `_cost_analysis` - Token counts, USD costs, projections
- `_quality_metrics` - Relevance score, efficiency rating
- `_sentiment_analysis` - Sentiment indicators, urgency flags
- `_conversation_intelligence` - Intent, user behavior, topics
- `_alerts` - High-cost warnings, urgent requests, negative experiences

### model_metrics_parse
Aggregates AI model performance metrics in 60-second windows:
- Groups by `model`, `status`, `remote_addr`
- Calculates event count and average request time
- Publishes `avg_request_time` as a gauge metric

### secops-pipeline
Extracts and publishes security operations metrics:
- `cpuPerc` and `memPerc` as gauge metrics
- Adds datasource field based on namespace

### jsonflatten
JSON extraction using Serde function to flatten nested structures from `_raw` field.

### dropnoemails
Filters out AI chat events that do not contain email addresses.

## Sample Data

This Pack includes 6 sample files for testing:

| Sample | Events | Description |
|--------|--------|-------------|
| `guarddemo_ai.log` | 323 | AI Guard analytics demo |
| `aichatbots.log` | 250 | AI chatbot conversations |
| `crowd.log` | 700 | CrowdStrike endpoint logs |
| `vpcflow.log.json` | 259 | AWS VPC flow logs |
| `az-secops.log` | 100 | Azure security operations |
| `guarddemo.log` | 323 | Guard security demo |

## Deployment

After installing this Pack:

1. Configure your Sources to set the appropriate `dataSource` field values:
   - Set `dataSource` to `crowdstrike` or `falcon` for CrowdStrike logs
   - Set `dataSource` to `okta_logs` for Okta identity logs
   - Set `dataSource` to `aws_logs`, `aws_cloudtrail`, or `aws_guardduty` for AWS logs
   - Set `dataSource` to `ai_chatlogs` for AI conversation logs
   - Set `dataSource` to `jenkins` or `appmonitoring` for deployment logs

2. For security operations metrics via HTTP, configure an HTTP Raw source with input ID `http_raw:inputsecops`.

3. Connect appropriate Destinations for your enriched data and published metrics.

## Upgrades

Upgrading certain Cribl Packs using the same Pack ID can have unintended consequences. See [Upgrading an Existing Pack](https://docs.cribl.io/stream/packs#upgrading) for details.

If you have customized the AI enrichment pipeline's cost rates or model configurations, export your modifications before upgrading and reapply them after installation.

## Release Notes

### Version 0.0.1 - 2025-01-19

Initial release featuring:
* Multi-source routing for CrowdStrike, Okta, AWS, Azure, and AI platforms
* AI conversation analytics with cost tracking for 20+ LLM models
* Sentiment analysis and intent categorization for chat logs
* Real-time metrics aggregation with 60-second windowing
* Security operations pipeline with CPU and memory metrics
* 6 sample data files for testing and validation

## Contributing to the Pack

To contribute to this Pack, or to report any issues or enhancement requests, please connect with the CriblCoffee team on [Cribl Community Slack](https://cribl-community.slack.com).

## Contact

To contact us please contact <aaron>. on community slack

## License

This Pack uses the following license: [`Apache 2.0`](https://github.com/criblio/appscope/blob/master/LICENSE).
