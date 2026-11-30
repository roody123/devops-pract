pipeline {
    agent any

    tools {
        nodejs 'NodeJS-20'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Загрузка исходного кода из GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Установка зависимостей npm...'
                sh 'npm ci || npm install'
            }
        }

        stage('Build React App') {
            steps {
                echo 'Сборка production-бандла Vite...'
                sh 'npm run build'
            }
        }

        stage('Test & Verify') {
            steps {
                echo 'Проверка целостности собранного бандла...'
                sh '''
                    test -d dist
                    test -f dist/index.html
                    echo "Сборка успешно проверена: index.html на месте"
                '''
            }
        }
    }

    post {
        success {
            echo 'Пайплайн завершён успешно: приложение готово к деплою!'
        }
        failure {
            echo 'Ошибка на одном из этапов сборки!'
        }
    }
}