@Library('jenkins-lib') _

helmDeploy(namespace: 'nginx') {
  sh '''
    helm repo add bitnami https://charts.bitnami.com/bitnami
    helm upgrade --install nginx bitnami/nginx -f values.yaml ----rollback-on-failure --wait
  '''
}