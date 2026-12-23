pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        SONAR_PROJECT_KEY = 'releaseshield'
        NEXUS_URL = 'YOUR_NEXUS_PRIVATE_IP:8081'
    }

    stages {

        stage('Git Checkout') {
            steps {
                deleteDir()
                git branch: 'master',
                    url: 'https://github.com/devops0014/dockerwebapp.git'
            }
        }

        stage('Maven Build and Test') {
            steps {
                sh 'mvn -B clean verify'
            }

            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml',
                          allowEmptyResults: true
                }
            }
        }

        stage('Verify Artifact') {
            steps {
                sh '''
                    test -s target/vprofile-v2.war
                    ls -lh target/vprofile-v2.war
                '''

                archiveArtifacts artifacts: 'target/vprofile-v2.war',
                                 fingerprint: true
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('mysonar') {
                    sh '''
                        mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                        -Dsonar.projectKey=$SONAR_PROJECT_KEY
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Nexus Artifact Upload') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: env.NEXUS_URL,
                    groupId: 'com.visualpathit',
                    version: "2.0.${env.BUILD_NUMBER}",
                    repository: 'releaseshield-releases',
                    credentialsId: 'nexus-credentials',
                    artifacts: [
                        [
                            artifactId: 'vprofile',
                            classifier: '',
                            file: 'target/vprofile-v2.war',
                            type: 'war'
                        ]
                    ]
                )
            }
        }
    }

    post {
        success {
            echo 'ReleaseShield: Build and Nexus publishing successful.'
        }

        failure {
            echo 'ReleaseShield: Pipeline failed. Check console output.'
        }

        always {
            echo "Build number: ${env.BUILD_NUMBER}"
        }
    }
}
