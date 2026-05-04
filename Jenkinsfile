pipeline {
    agent any

    environment {
        REPO_A_URL = 'https://github.com/lwinkoko96/grpc.git'
        REPO_C_URL = 'https://github.com/lwinkoko96/doxygen-warning-parser.git'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Clone RepoA') {
            steps {
                dir('repoA') {
                    git branch: 'master', url: "${REPO_A_URL}"
                }
            }
        }

        stage('Generate Doxygen Config') {
            steps {
                dir('repoA') {
                    sh '''
                        doxygen -g Doxyfile
                    '''
                }
            }
        }

        stage('Update Doxygen Config With Warning Log') {
            steps {
                dir('repoA') {
                    sh '''
                        sed -i 's|^INPUT .*|INPUT = src|' Doxyfile
                        sed -i 's|^RECURSIVE .*|RECURSIVE = YES|' Doxyfile
                        sed -i 's|^GENERATE_HTML .*|GENERATE_HTML = YES|' Doxyfile
                        sed -i 's|^GENERATE_LATEX .*|GENERATE_LATEX = NO|' Doxyfile
                        sed -i 's|^GENERATE_XML .*|GENERATE_XML = NO|' Doxyfile
                        sed -i 's|^OUTPUT_DIRECTORY .*|OUTPUT_DIRECTORY = doxygen-output|' Doxyfile
                        sed -i 's|^WARNINGS .*|WARNINGS = YES|' Doxyfile
                        sed -i 's|^WARN_LOGFILE .*|WARN_LOGFILE = doxygen_warnings.log|' Doxyfile
                    '''
                }
            }
        }

        stage('Run Doxygen') {
            steps {
                dir('repoA') {
                    sh '''
                        doxygen Doxyfile || true

                        if [ ! -f doxygen_warnings.log ]; then
                            touch doxygen_warnings.log
                        fi

                        ls -lh doxygen_warnings.log
                    '''
                }
            }
        }

        stage('Package Documentation') {
            steps {
                dir('repoA') {
                    sh '''
                        tar -czf doc.tar.gz -C doxygen-output html
                        ls -lh doc.tar.gz
                    '''
                }
            }
        }

        stage('Clone RepoC') {
            steps {
                dir('repoC') {
                    git branch: 'main', url: "${REPO_C_URL}"
                }
            }
        }

        stage('Install Python Dependencies') {
            steps {
                dir('repoC') {
                    sh '''
                        if [ -s requirements.txt ]; then
                            python3 -m pip install -r requirements.txt
                        else
                            echo "No Python dependencies required"
                        fi
                    '''
                }
            }
        }

        stage('Run Python Parser') {
            steps {
                sh '''
                    cp repoA/doxygen_warnings.log repoC/doxygen_warnings.log
                    cd repoC
                    python3 parser.py doxygen_warnings.log
                    ls -lh doxygen_warnings.csv
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'repoA/doc.tar.gz, repoA/doxygen_warnings.log, repoC/doxygen_warnings.csv', fingerprint: true
            }
        }
    }
}
