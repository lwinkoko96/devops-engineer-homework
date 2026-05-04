pipeline {
    agent any

    environment {
        REPO_A_URL = 'https://github.com/lwinkoko96/grpc.git'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Clone RepoA') {
            steps {
                git branch: 'master', url: "${REPO_A_URL}"
            }
        }

        stage('Generate Doxygen Config') {
            steps {
                sh '''
                    doxygen -g Doxyfile
                '''
            }
        }

        stage('Update Doxygen Config') {
            steps {
                sh '''
                    sed -i 's|^INPUT .*|INPUT = src|' Doxyfile
                    sed -i 's|^RECURSIVE .*|RECURSIVE = YES|' Doxyfile
                    sed -i 's|^GENERATE_HTML .*|GENERATE_HTML = YES|' Doxyfile
                    sed -i 's|^GENERATE_LATEX .*|GENERATE_LATEX = NO|' Doxyfile
                    sed -i 's|^GENERATE_XML .*|GENERATE_XML = NO|' Doxyfile
                    sed -i 's|^OUTPUT_DIRECTORY .*|OUTPUT_DIRECTORY = doxygen-output|' Doxyfile
                '''
            }
        }

        stage('Run Doxygen') {
            steps {
                sh '''
                    doxygen Doxyfile
                '''
            }
        }

        stage('Package Documentation') {
            steps {
                sh '''
                    tar -czf doc.tar.gz -C doxygen-output html
                    ls -lh doc.tar.gz
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'doc.tar.gz', fingerprint: true
            }
        }
    }
}
