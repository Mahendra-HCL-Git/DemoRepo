pipeline {
  agent any
  tools { 
        maven 'maven_3_9_16'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=mahendra-hcl-git_mahendra-juice-shop -Dsonar.organization=mahendra-hcl-git -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=7478cf206f0a644eb443180342a79dad4622f06e'
			}
        } 
  }
}
