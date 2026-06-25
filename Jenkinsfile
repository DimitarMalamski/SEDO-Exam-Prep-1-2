pipeline {
    agent none

    stages {
        stage('CI') {
            when {
                beforeAgent true
                anyOf {
                    branch 'main'
                    branch 'feature'
                }
            }

            agent any

            stages {
                stage('Dotnet Restore') {
                    steps {
                        bat 'dotnet restore'
                    }
                }

                stage('Dotnet Build') {
                    steps {
                        bat 'dotnet build --no-restore'
                    }
                }

                stage('Dotnet Test') {
                    steps {
                        bat 'dotnet test --no-build --verbosity normal'
                    }
                }
            }
        }
    }
}