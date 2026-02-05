pipeline {
  agent any

  options {
    timestamps()
  }

  environment {
    TF_DIR = "infra"
  }

  stages {
    stage("Checkout") {
      steps {
        checkout scm
      }
    }


    stage("Terraform validate") {
      steps {
        sh """
          cd ${TF_DIR}
          terraform init
          terraform validate
        """
      }
    }

    stage("Terraform plan") {
      steps {
        sh """
          cd ${TF_DIR}
          terraform plan   -out=tfplan
          terraform show -json tfplan > tfplan.json

        """
      }
    }

  }
 
}