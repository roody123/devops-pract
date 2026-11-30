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

        stage('Deploy to Nginx') {
            steps {
                echo 'Выкладка собранного приложения на веб-сервер Nginx...'
                sh '''
                    rm -rf /var/www/carsharing/*
                    cp -r dist/* /var/www/carsharing/
                    echo "Деплой завершён! Сайт доступен на http://localhost:8081"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD пайплайн завершён успешно!'
        }
        failure {
            echo 'Ошибка на одном из этапов сборки!'
        }
    }
}