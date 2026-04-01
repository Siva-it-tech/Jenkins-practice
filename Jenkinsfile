pipeline {
    agent any
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        disbaleConcurrentBuilds()
        timestamps()
    }
    stages{
        stage('Hello World') {
            steps {
                echo 'Hi, This is Siva. This is my first jenkins integration with KodeKloud with my github'
            }
        }
    }
}
