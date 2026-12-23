# Final-Project-IBM
AI Cybersecurity Awareness and Fraud Prevention Agent
## 🖥️ Agent Workflow Implementation – IBM Langflow Desktop

The AI Cybersecurity Awareness and Fraud Prevention Agent is implemented using IBM Langflow Desktop with an Agent-based workflow powered by the **IBM Granite 4-H Small Language Model**.

### Workflow Components

The workflow consists of three main components:

1. **Chat Input:** Accepts user queries, suspicious messages, emails, and URLs for cybersecurity analysis.
2. **Agent:** Uses the IBM Granite 4-H Small Language Model to understand user requests, analyse potential cybersecurity threats, and generate appropriate responses based on the configured agent instructions. It also supports tool integration.
3. **Chat Output:** Displays the AI-generated analysis, identified risk indicators, and cybersecurity recommendations.

### Workflow Execution

1. The user submits a cybersecurity-related query through Chat Input.
2. The input is forwarded to the AI Agent.
3. The IBM Granite model processes the request according to the configured agent instructions.
4. The agent generates a response based on the available information and connected tools.
5. The final response is displayed through Chat Output.

### Technology Used

- IBM Langflow Desktop
- IBM Granite 4-H Small Language Model
- Agent-based AI workflow
- Chat Input and Chat Output components

### Implementation Status

The basic agent workflow has been configured successfully. Further tool integrations can extend the workflow with external URL reputation checking, phishing analysis, and cybersecurity knowledge sources.
