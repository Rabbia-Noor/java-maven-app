#!/usr/bin/env groovy

@Library('jenkins-shared-library')
def gv

pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }

        stage("run test") {
            steps {
                script {
                    gv.runTest()
                }
            }
        }

        stage("build jar") {
            steps {
                script {
<<<<<<< HEAD
		    buildJar()
=======
                    buildJar()
>>>>>>> origin/jenkins-shared-lib
                }
            }
        }

        stage("build image") {
            steps {
                script {
<<<<<<< HEAD
                    buildImage()
=======
                    buildImage 'java-maven-app:5.0'
>>>>>>> origin/jenkins-shared-lib
                }
            }
        }

        stage("deploy") {
            steps {
                script {
                    dockerLogin()
                    dockerPush 'java-maven-app:5.0'
                }
            }
        }
<<<<<<< HEAD
    }
=======
    }   
>>>>>>> origin/jenkins-shared-lib
}
