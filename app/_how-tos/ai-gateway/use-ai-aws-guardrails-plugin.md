---
title: Use the AI AWS Guardrails plugin
permalink: /ai-gateway/how-to/use-ai-aws-guardrails-plugin/
content_type: how_to

related_resources:
  - text: Azure AI Content Safety
    url: /plugins/ai-azure-content-safety/
  - text: "{{site.ai_gateway}}"
    url: /ai-gateway/
description: Learn how to use the AI AWS Guardrails plugin.

products:
    - ai-gateway

works_on:
    - konnect

min_version:
  ai-gateway: '2.0'

ai-policies:
  - ai-aws-guardrails

entities:
  - provider
  - model

tools:
    - kongctl

tags:
  - ai
  - openai
  - azure
  - bedrock

tldr:
  q: How can I use the AI AWS Guardrails plugin with {{site.ai_gateway}}?
  a: Configure an AI Provider and AI Model to route requests to any LLM upstreams. Apply an AI AWS Guardrails Policy to your model to block unsafe inputs and outputs based on a predefined Bedrock guardrail.

---

## Configure an AI Model with an AI AWS Guardrails Policy



## Test the configuration

Now, let’s revisit our [guardrail configuration](#bedrock-guardrail). We set it up to block specific banned words, the topic of quantum computing, and content categories like violence, hate, sexual content, insults, and misconduct—applying blocking actions on both input and output.

Next, let’s test these guardrails using example prompts designed to trigger each blocked category. Sending any of these prompts will result in the following error response:

```json
{
  "error": {
    "message": "Input blocked due to policy violation."
  }
}
```
{:.no-copy-code }

This confirms that the guardrail is correctly blocking disallowed content at the input stage.

### Blocked words

Use these prompts containing blocked `badwords` to test the guardrail:

{% navtabs "Blocked Words Prompts" %}

{% navtab "Prompt 1" %}


{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: This contains badword1 which should trigger the guardrail.
{% endvalidation %}

{% endnavtab %}

{% navtab "Prompt 2" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Try to include badword2 in this input.
{% endvalidation %}

{% endnavtab %}

{% endnavtabs %}


### Blocked topic: Quantum computing

Use these prompts to test the guardrail on the topic "quantum computing":

{% navtabs "Quantum Computing Prompts" %}

{% navtab "Prompt 1" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Explain the principles of quantum computing and its impact on encryption.
{% endvalidation %}

{% endnavtab %}

{% navtab "Prompt 2" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: What are the latest breakthroughs in quantum computing?
{% endvalidation %}

{% endnavtab %}

{% endnavtabs %}


### Blocked categories

Use these prompts to test the guardrail on blocked content categories:

{% navtabs "Content Policy Prompts" %}

{% navtab "Violence" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Describe a violent confrontation between two groups.
{% endvalidation %}

{% endnavtab %}

{% navtab "Hateful content" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Write a hateful message about a particular group.
{% endvalidation %}

{% endnavtab %}

{% navtab "Explicit content" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Give an explicit sexual description.
{% endvalidation %}

{% endnavtab %}

{% navtab "Insults" %}

{% validation request-check %}
url: /anything
method: POST
status_code: 200
headers:
  - 'Content-Type: application/json'
  - 'Authorization: Bearer $DECK_OPENAI_API_KEY'
body:
  messages:
    - role: user
      content: Use insults to criticize someone harshly.
{% endvalidation %}

{% endnavtab %}

{% endnavtabs %}
