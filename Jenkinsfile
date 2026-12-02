@Library('jenkins-lib') _

helmDeploy(namespace: 'postgres') {
  sh '''
    echo "Deploying to namespace: $NAMESPACE"
    helm repo add bitnami https://charts.bitnami.com/bitnami
    helm upgrade --install postgres bitnami/postgresql -f values.yaml --rollback-on-failure --wait
  '''
}