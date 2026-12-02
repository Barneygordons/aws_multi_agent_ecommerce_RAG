This project involes engineering a multi-agent customer support system built with the Strands Agents SDK and Amazon Bedrock AgentCore. An orchestrator reads each customer request, sends it to the right specialist agent, and hands the findings to a communication agent that writes the reply.

An orchestrator routing to four specialist agents with a shared DynamoDB workflow state (optimistic locking), parallel multi-agent RAG over three Knowledge Bases on S3 Vectors, Bedrock Guardrails, AgentCore Memory, and X-Ray tracing (120/120 on the automated suite)

Result: the automated suite scores 120/120, the guardrail passes 8 of 8 allow/block checks, and the X-Ray service map shows the full call chain with 0 errors.

Customer request
      |
OrchestratorAgent (Claude Haiku 4.5, temperature 0.0)   routes + manages WorkflowState
      |
      +--> InventoryAgent      (Sonnet 4.5, 0.1)  DynamoDB lookups: orders, customer tier
      +--> RefundAgent         (Sonnet 4.5, 0.1)  30-day Standard / 60-day Premium decision
      +--> PolicyAgent         (Sonnet 4.5, 0.2)  multi-agent RAG coordinator
      |        +--> ReturnsPolicyRetrieverAgent   -> Knowledge Base (returns)   \
      |        +--> ShippingPolicyRetrieverAgent  -> Knowledge Base (shipping)    > parallel, ThreadPoolExecutor
      |        +--> WarrantyPolicyRetrieverAgent  -> Knowledge Base (warranty)   /
      +--> CommunicationAgent  (Sonnet 4.5, 0.3)  writes the final customer reply

Shared state: DynamoDB WorkflowState table (optimistic locking on a version field)
Safety: Bedrock Guardrail (version 1) on the five main agents
Hosting: AgentCore Runtime (PUBLIC, HTTP) deployed with the AgentCore CLI
Observability: CloudWatch Logs (INFO) + X-Ray (100% sampling)

Issues noted:
Rounding. Rounding the discount first gave $134.95. Rounding only at the end gives the correct $134.96.
Follow-up messages in one chat session failed because the session row already existed. initialize_session now resets it.
Route ran before the session existed. The orchestrator model called initialize_session and a route tool in the same step. Fixed by telling it to call one tool at a time.