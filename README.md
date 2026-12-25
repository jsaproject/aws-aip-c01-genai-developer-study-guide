# AWS Certified Generative AI Developer – Professional (AIP-C01) Study Guide and Practice Questions (2026)

Practical open study guide for **AWS Certified Generative AI Developer – Professional (AIP-C01)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT AIP-C01 Study Guide](https://passitstudy.com/en/guides/aws_aip_c01/) ([Español](https://passitstudy.com/guides/aws_aip_c01/) | [Português](https://passitstudy.com/pt-br/guides/aws_aip_c01/))

## Exam format at a glance

- **Exam code:** `AIP-C01`
- **Vendor:** AWS
- **Mock format:** 65 questions in 180 minutes
- **Passing threshold:** 75%
- **Official syllabus:** [AWS official exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/)

## Official syllabus domains and weights

Focus your first study sessions on **Foundation Model Integration, Data Management, and Compliance** (31% of the exam).

| Domain | Weight |
| :--- | :---: |
| Foundation Model Integration, Data Management, and Compliance | 31% |
| Implementation and Integration | 26% |
| AI Safety, Security, and Governance | 20% |
| Operational Efficiency and Optimization for GenAI Applications | 12% |
| Testing, Validation, and Troubleshooting | 11% |

## High-yield concepts and exam traps

### Bedrock Guardrails

Bedrock Guardrails is a configurable and reusable layer evaluated alongside the model (pre-inference on input and post-inference on output) to block harmful content, prohibited topics, specific words, sensitive data, and claims not grounded in context.

- Configuration: content filters with strength and thresholds; denied topics by name and definition; custom word lists.
- Sensitive information filter: detects PII and blocks or redacts it (replaces with a placeholder) in the prompt or response.
- Grounding check (contextual grounding): measures grounding against retrieved context and relevance to the query; set a threshold, below which it blocks.
- Applied in InvokeModel/Converse with guardrailIdentifier + guardrailVersion; can be enforced by an IAM policy with a condition.
- Use guardrail versions (DRAFT vs numbered version) to test and then pin in production.

### Foundation model selection

Like choosing a car for daily delivery: you don't pick the most powerful one; you pick the one that fits your budget, arrives on time, and carries your load.

Choose the smallest model that meets accuracy, modality, context, latency, and compliance requirements; scale only if evaluation with your own data requires it. Document the decision and revisit it when cost, version, or requirements change.

- **Classify, extract JSON, summarize short texts**: small, cheap model
- **Multi-step reasoning, complex code, or agent planning**: frontier model
- **Image or scanned document in the input**: model with native vision
- **Generate embeddings**: dedicated embeddings model, not a chat model

### Inference APIs and Converse

InvokeModel is the direct per-model API: you send a model-specific JSON body (modelId + body + contentType/accept) and receive the response in the provider's same format. Converse is the unified API: same fields for any Bedrock model, with messages[] (role user/assistant), system[], inferenceConfig, and content blocks.

- **inferenceConfig**: maxTokens, temperature, topP, stopSequences (request parameters)
- **additionalModelRequestFields**: model-specific parameters (e.g., topK) that are not in the common interface
- **message.content**: list of blocks: text, image, document, toolUse, toolResult
- **Image or document**: block with source (base64 bytes or s3Location), not a plain string

### Model right-sizing and routing

Like messaging: for a short errand you use a bicycle; for a move, a van. If the bicycle can't get there, switch to a van.

Right-sizing is choosing the smallest model that meets quality, latency, context, and security. Routing is sending each query to the appropriate model or route: simple to a small model, complex to a large or specialized model.

- Classify or score difficulty before calling the model.
- Use fallback: if the small model does not meet the threshold, escalate to the large model.
- Consider context, multimodality, and sensitive data.
- Measure quality and cost per route; avoid rigid rule-based routing without evaluation.

### Generative AI fundamentals and foundation models

A foundation model is like a chef who already knows how to cook everything; you just give them the ingredients (prompt) and they prepare the dish (inference) without teaching them to cook again.

Generative AI = branch that creates new content (text, image, audio, code) by predicting the next piece of information based on what it has learned. Unlike classic discriminative AI, which only classifies or labels.

- Foundation model: pre-trained on massive data and adaptable via prompt, RAG, or fine-tuning.
- LLM: predicts the next token autoregressively; it does not "know", it estimates probabilities.
- Multimodal: input or output with more than one data type (text, image, audio, video).
- Generative inference: running the model to produce output, token by token, on each call.
- Training = done by the provider; inference = what you pay per request.

## Sample practice questions (with explanations)

### Question 1

A company is implementing a serverless inference API by using AWS Lambda. The API will dynamically invoke multiple AI models hosted on Amazon Bedrock. The company needs to design a solution that can switch between model providers without modifying or redeploying Lambda code in real time. The design must include safe rollout of configuration changes and validation and rollback capabilities. Which solution will meet these requirements?

- **A.** Store the active model provider in AWS Systems Manager Parameter Store. Configure a Lambda function to read the parameter at runtime to determine which model to invoke.
- **B.** Store the active model provider in AWS AppConfig. Configure a Lambda function to read the configuration at runtime to determine which model to invoke.
- **C.** Configure an Amazon API Gateway REST API to route requests to separate Lambda functions. Hardcode each Lambda function to a specific model provider. Switch the integration target manually.
- **D.** Store the active model provider in a JSON file hosted on Amazon S3. Use AWS AppConfig to reference the S3 file as a hosted configuration source. Configure a Lambda function to read the file through AppConfig at runtime to determine which model to invoke.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

The question evaluates dynamic configuration management for serverless inference. B uses AWS AppConfig, which supports validators, gradual deployment, and automatic rollback; Lambda reads the configuration at runtime and selects the Bedrock model. A only stores the value in Parameter Store, without built-in validation or rollback. C forces changes to integrations and redeployment. D adds S3 as a hosted source, but AppConfig already manages the configuration and the JSON file does not provide the required control.

</details>

### Question 2

A company has set up Amazon Q Developer Pro licenses for all developers at the company. The company maintains a list of approved resources that developers must use when developing applications. The approved resources include internal libraries, proprietary algorithmic techniques, and sample code with approved styling. A new team of developers is using Amazon Q Developer to develop a new Java-based application. The company must ensure that the new developer team uses the company's approved resources. The company does not want to make project-level modifications. Which solution will meet these requirements?

- **A.** Create a Git repository that contains all of the approved internal libraries, algorithms, and code samples. Include this Git repository in the application project locally as part of the workspace. Ensure that the developers use the workspace context to retrieve suggestions from the Git repository.
- **B.** In the project root folder, create a folder named amazonq/rules. Add the approved internal libraries, algorithms, and code samples to the folder.
- **C.** Create a folder in the application project named rules. Store the guidelines and code in the folder for Amazon Q Developer to reference for code suggestions.
- **D.** Create an Amazon Q Developer customization that includes the approved data sources. Ensure that the developers use the customization to develop the application.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

AIP-C01 values the governed use of corporate resources with Amazon Q Developer. D creates a customization with the approved sources and developers use it, making suggestions based on internal code and algorithms without touching projects. A requires including a repository in the workspace and using context manually. B and C propose local rules or project folders, which implies modifications and does not guarantee centralized access to all approved sources. Customization is the managed and consistent option for the team.

</details>

### Question 3

A company runs a Retrieval Augmented Generation (RAG) application that uses Amazon Bedrock Knowledge Bases to perform regulatory compliance queries. The application uses the RetrieveAndGenerateStream API. The application retrieves relevant documents from a knowledge base that contains more than 50,000 regulatory documents, legal precedents, and policy updates. The RAG application is producing suboptimal responses because the initial retrieval often returns semantically similar but contextually irrelevant documents. The poor responses are causing model hallucinations and incorrect regulatory guidance. The company needs to improve the performance of the RAG application so it returns more relevant documents. Which solution will meet this requirement with the LEAST operational overhead?

- **A.** Deploy an Amazon SageMaker endpoint to run a fine-tuned ranking model. Use an Amazon API Gateway REST API to route requests. Configure the application to make requests through the REST API to rerank the results.
- **B.** Use Amazon Comprehend to classify documents and apply relevance scores. Integrate the RAG application's reranking process with Amazon Textract to run document analysis. Use Amazon Neptune to perform graph-based relevance calculations.
- **C.** Implement a retrieval pipeline that uses the Amazon Bedrock Knowledge Bases Retrieve API to perform initial document retrieval. Call the Amazon Bedrock Rerank API to rerank the results. Invoke the InvokeModelWithResponseStream operation to generate responses.
- **D.** Use the latest Amazon reranker model through the reranking configuration within Amazon Bedrock Knowledge Bases. Use the model to improve document relevance scoring and to reorder results based on contextual assessments.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

The problem is semantically similar but contextually irrelevant retrieval in a large knowledge base. D enables the reranking model in Amazon Bedrock Knowledge Bases, which reorders results by contextual relevance before RetrieveAndGenerateStream, with managed operation and lower overhead. A implements a classifier in SageMaker and API Gateway, with more infrastructure. B combines Comprehend, Textract, and Neptune, overdimensioned and complex. C uses Retrieve and Rerank manually and InvokeModelWithResponseStream, which allows control but requires more orchestration than the native configuration.

</details>

### Question 4

A company has a generative AI (GenAI) application that uses Amazon Bedrock to provide real- time responses to customer queries. The company has noticed intermittent failures with API calls to foundation models (FMs) during peak traffic periods. The company needs a solution to handle transient errors and provide detailed observability into FM performance. The solution must prevent cascading failures during throttling events and provide distributed tracing across service boundaries to identify latency contributors. The solution must also enable correlation of performance issues with specific FM characteristics. Which solution will meet these requirements?

- **A.** Implement a custom retry mechanism with a fixed delay of 1 second between retries. Configure Amazon CloudWatch alarms to monitor the application's error rates and latency metrics.
- **B.** Configure the AWS SDK with standard retry mode and exponential backoff with jitter. Use AWS X-Ray tracing with annotations to identify and filter service components.
- **C.** Implement client-side caching of all FM responses. Add custom logging statements in the application code to record API call durations.
- **D.** Configure the AWS SDK with adaptive retry mode. Use AWS CloudTrail distributed tracing to monitor throttling events.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

The requirement is resilience to transient errors and latency traceability across services. B configures standard retries with exponential backoff and jitter, which reduce cascading failures during throttling, and uses X-Ray with annotations to filter and correlate components and FM features. A uses fixed delay, which can worsen throttling. C relies on cache and custom logs, without distributed tracing or a robust retry policy. D uses adaptive retry, but CloudTrail records API events and does not offer distributed traces or per-component latency like X-Ray.

</details>

### Question 5

A financial services company needs to pre-process unstructured data such as customer transcripts, financial reports, and documentation. The company stores the unstructured data in Amazon S3 to support an Amazon Bedrock application. The company must validate data quality, create auditable metadata, monitor data metrics, and customize text chunking to optimize foundation model (FM) performance. Which solution will meet these requirements with the LEAST development effort?

- **A.** Use Amazon SageMaker Data Wrangler to create a data flow. Configure Amazon CloudWatch metrics and alarms to monitor data quality. Use a custom AWS Lambda function to pre-process the data. Load processed data into Amazon Bedrock.
- **B.** Set up an AWS Glue crawler to catalog data sources. Create AWS Glue ETL jobs to run custom transformation scripts. Use AWS Glue Data Quality to validate and monitor data quality. Load processed data into Amazon Bedrock.
- **C.** Use Amazon Comprehend to extract entities. Create an AWS Lambda function to chunk text. Run Amazon Athena to query and validate data quality. Load processed data into Amazon Bedrock.
- **D.** Create an AWS Step Functions workflow to orchestrate data pre-processing tasks. Run custom code on Amazon EC2 instances. Use Amazon SageMaker Model Monitor to monitor data quality. Load processed data into Amazon Bedrock.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

In the AIP-C01 exam context, AWS Glue is the managed option with the least effort for cataloging, transforming, and validating data in S3. The crawler generates auditable metadata, ETL jobs allow customizing chunking, and Glue Data Quality validates and monitors quality. Options A, C, and D require more custom code, manual orchestration, or services that do not integrally cover data quality and cataloging.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [AIP-C01 Study Guide on PassIT](https://passitstudy.com/en/guides/aws_aip_c01/)
- **5 more explained exam questions:** [AIP-C01 Free Exam Questions](https://passitstudy.com/en/certifications/aws_aip_c01/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free AIP-C01 mock exam](https://passitstudy.com/en/demo/aws_aip_c01/#demo)
- **Complete bank (1,264 explained questions, 150 flashcards, 54 cheat-sheet cards, 5 guide chapters, €2.99 one-time, no subscription):** [AIP-C01 Certification Pack](https://passitstudy.com/en/certifications/aws_aip_c01/)

## Disclaimer

Independent exam preparation notes written from public AWS exam objectives. Not affiliated with or endorsed by AWS. Contains original practice questions, never leaked dumps.
