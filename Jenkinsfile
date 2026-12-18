pipeline {
  agent any
  tools { 
        maven 'Maven_3_8_4'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {     
                sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=demobugapp_demobugapp -Dsonar.organization=demobugapp -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=02d6d9a476e6ca63d4cc97ccbf53aac3f3900c12'
                        }
        } 
  }
}
