pipeline {
    agent any

    environment {
        S3_BUCKET          = 's3-demo-dec04'     
        // CLOUDFRONT_DIST_ID = 'ELR02OKBX129U'        
    }

    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main',
                    credentialsId: 'project-git',
                    url: 'https://github.com/logaprasathkiaq/TaskDec04.git'
            }
        }

        stage('NPM Install & Build') {
            steps {
                    sh "npm install"
                    sh "npm run build"
            }
        }

        stage('Deploy to S3 Bucket') {
            steps {
                withCredentials([aws(
                    credentialsId: 'PT-AWS',
                    accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                    secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh "aws s3 sync build/ s3://${S3_BUCKET} --delete"
                }
            }
        }

        // stage('CloudFront Invalidation') {
        //     steps {
        //         withCredentials([aws(
        //             credentialsId: 'PT-AWS',
        //             accessKeyVariable: 'AWS_ACCESS_KEY_ID',
        //             secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
        //         )]) {
        //             sh "aws cloudfront create-invalidation --distribution-id ${CLOUDFRONT_DIST_ID} --paths '/*'"
        //         }
        //     }
        // }
    }
}
