@Library('jenkins-lib') _

properties([
  parameters([
    string(name: 'OLLAMA_URL',   defaultValue: 'http://ollama.jenkins.svc.cluster.local:11434', description: 'Ollama base URL'),
    string(name: 'OLLAMA_MODEL', defaultValue: 'qwen2.5-coder:7b',                    description: 'Model used for failure analysis (must be pulled in Ollama)'),
    string(name: 'GEMINI_MODEL', defaultValue: 'gemini-3.6-flash',                    description: 'Gemini model for comparison (API key from credential apikey_gemini). Leave empty to skip Gemini.'),
    string(name: 'MAX_DEPLOY_ATTEMPTS', defaultValue: '2',                    description: 'Deploy attempts, including retries after an accepted AI fix')
  ])
])

helmDeploy(namespace: 'litellm') {
  aiDeployer(
    namespace  : env.NAMESPACE ?: 'litellm',
    release    : 'redis',
    logFile    : 'helm-deploy.log',
    ollamaUrl  : params.OLLAMA_URL ?: 'http://ollama.jenkins.svc.cluster.local:11434',
    ollamaModel: params.OLLAMA_MODEL ?: 'qwen2.5-coder:7b',
    geminiModel: params.GEMINI_MODEL != null ? params.GEMINI_MODEL : 'gemini-3.6-flash',
    geminiCredentialsId: 'apikey_gemini',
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
        helm upgrade --install redis oci://registry-1.docker.io/bitnamicharts/redis \
                    --namespace $NAMESPACE \
                    --set architecture=standalone \
                    --set auth.password="Admin@123" \
                    --set master.persistence.size=2Gi \
                    --set global.StorageClass=rook-ceph-block \
      ) > helm-deploy.log 2>&1
      rc=$?
      cat helm-deploy.log
      exit $rc
    '''
  }
}
