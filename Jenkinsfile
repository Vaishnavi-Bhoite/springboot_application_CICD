pipeline {
    agent any

    tools {
        jdk 'java 21'
        gradle 'gradle'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Vaishnavi-Bhoite/springboot_application_CICD.git'
            }
        }

        stage('Build') {
            steps {
                bat 'gradle clean build'
            }
        }
       stage('Transfer Files') {
    steps {
        sshPublisher(publishers: [
            sshPublisherDesc(
                configName: 'server',
                transfers: [
                    sshTransfer(
                        sourceFiles: 'build/libs/spring-petclinic-4.0.0-SNAPSHOT.jar',
                        removePrefix: 'build/libs',
                        remoteDirectory: ''
                    ),
                    sshTransfer(
                        sourceFiles: 'Dockerfile',
                        removePrefix: '',
                        remoteDirectory: ''
                    )
                ]
            )
        ])
    }
}
stage('Docker Build and Push') {
    steps {
        sshPublisher(publishers: [
            sshPublisherDesc(
                configName: 'server',
                transfers: [
                    sshTransfer(
                        execCommand: '''
                            cd /opt/docker
                            docker build -t vaishnavibhoite/springboot_application_cicd:latest .
                            docker push vaishnavibhoite/springboot_application_cicd
                        '''
                    )
                ]
            )
        ])
    }
}
   stage('Deploy Application') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'server',
                            transfers: [
                                sshTransfer(
                                    execCommand: '''
                                        cd /opt/docker
                                        docker pull vaishnavibhoite/springboot_application_cicd:latest
                                        docker stop springboot_application_cicd || true
                                        docker rm springboot_application_cicd || true
                                        docker run -d \
                                            --name springboot_application_cicd \
                                            -p 8080:8080 \
                                            --restart unless-stopped \
                                            vaishnavibhoite/springboot_application_cicd:latest
                                    '''
                                )
                            ],
                            verbose: true
                        )
                    ]
                )
            }
        }
    }
    }
}
