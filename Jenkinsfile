@Library('jenkins-lib') _

properties([
  parameters([
    string(name: 'GATEWAY_URL',  defaultValue: 'http://litellm-litellm-gateway.litellm.svc.cluster.local:4000', description: 'LLM gateway (LiteLLM) base URL'),
    string(name: 'OLLAMA_ALIAS', defaultValue: 'ollama-qwen',  description: 'Gateway model alias for the local model. Blank = default.'),
    booleanParam(name: 'ENABLE_GEMINI', defaultValue: true,    description: 'Also ask Gemini, to compare with Ollama'),
    string(name: 'GEMINI_ALIAS', defaultValue: 'gemini-flash', description: 'Gateway model alias for Gemini. Blank = default.'),
    choice(name: 'RESPONSE_FORMAT', choices: ['json_schema', 'json_object', 'none'], description: 'How the models are asked for JSON'),
    string(name: 'MAX_DEPLOY_ATTEMPTS', defaultValue: '2',     description: 'Deploy attempts, including retries after an accepted AI fix')
  ])
])

helmDeploy(namespace: 'postgres') {
  aiDeployer(
    namespace  : env.NAMESPACE ?: 'postgres',
    release    : 'postgres',
    logFile    : 'helm-deploy.log',
    // Both models go through the LiteLLM gateway; the gateway holds the Gemini key.
    gatewayUrl : params.GATEWAY_URL?.trim() ?: 'http://litellm-litellm-gateway.litellm.svc.cluster.local:4000',
    gatewayCredentialsId: 'llm_gateway_key',
    ollamaAlias: params.OLLAMA_ALIAS?.trim() ?: 'ollama-qwen',
    geminiAlias: (params.ENABLE_GEMINI == false) ? '' : (params.GEMINI_ALIAS?.trim() ?: 'gemini-flash'),
    responseFormat: params.RESPONSE_FORMAT ?: 'json_schema',
    maxAttempts: (params.MAX_DEPLOY_ATTEMPTS ?: '2') as int,
    approvalTimeoutMinutes: 30
  ) {
    // Helm output goes to helm-deploy.log so it can be sent to the LLMs on failure,
    // and is still printed to the console.
    sh '''
      set +e
      echo "Deploying to namespace: $NAMESPACE"
      (
        set -e
        helm repo add bitnami https://charts.bitnami.com/bitnami --force-update
        helm repo update bitnami
        helm upgrade --install postgres bitnami/postgresql -n "$NAMESPACE" -f values.yaml \
          --rollback-on-failure --wait --timeout 5m
      ) > helm-deploy.log 2>&1
      rc=$?
      cat helm-deploy.log
      exit $rc
    '''
  }
}
