pipeline {
 agent any
 stages {
 stage('Clone') {
 steps {
 git branch: 'main',
 url:'https://github.com/AdityaRaj1010/ImmutableStringGuava.git'
 }
 }
 stage('Build') {
 steps {
 sh 'mvn clean install'
 }
 }
 stage('Execute') {
 steps {
 sh 'mvn exec:java -Dexec.mainClass="com.example.App"'
 }
}
 }
}

