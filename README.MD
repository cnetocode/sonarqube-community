#Enviar relatório frontend para sonar

`sonar   -Dsonar.host.url=http://sonarqube.local.itamaraty.local:9000   -Dsonar.token=sqp_d3fdf9e6a43c432790d8284bdfc342a907978c77   -Dsonar.projectKey=sigef-frontend`

#Enviar relatório backend para sonar

npm run test:cov &&
sonar \
  -Dsonar.host.url=http://sonarqube.local.itamaraty.local:9000 \
  -Dsonar.token=sqp_4761d7befc4fded49fe51f6cbe3e7a9725de1aa9 \
  -Dsonar.projectKey=abaco-backend \
  -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
  -Dsonar.testExecutionReportPaths=coverage/sonar-report.xml