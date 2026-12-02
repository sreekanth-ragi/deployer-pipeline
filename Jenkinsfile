@Library('jenkins-lib') _

properties([
  parameters([
    string(name: 'OLLAMA_URL',   defaultValue: 'http://ollama.jenkins.svc.cluster.local:11434', description: 'Ollama base URL'),
    string(name: 'OLLAMA_MODEL', defaultValue: 'qwen2.5-coder:7b',                    description: 'Model used for failure analysis (must be pulled in Ollama)'),
    string(name: 'MAX_DEPLOY_ATTEMPTS', defaultValue: '2',                    description: 'Deploy attempts, including retries after an accepted AI fix')
  ])
])

helmDeploy(namespace: 'postgres') {
  aiDeployer(
    namespace  : env.NAMESPACE ?: 'postgres',
    release    : 'postgres',
    logFile    : 'helm-deploy.log',
    ollamaUrl  : params.OLLAMA_URL ?: 'http://ollama.jenkins.svc.cluster.local:11434',
    model      : params.OLLAMA_MODEL ?: 'qwen2.5-coder:7b',
    maxAttempts: (params.MAX_DEPLOY_ATTEMPTS ?: '2') as int,
    approvalTimeoutMinutes: 30
  ) {
    // Helm output goes to helm-deploy.log so it can be sent to Ollama on failure,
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
