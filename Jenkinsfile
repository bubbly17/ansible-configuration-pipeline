
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Check Tools') {
            steps {
                sh '''
                    echo "Checking Ansible installation..."
                    ansible --version

                    echo "Checking AWS CLI..."
                    aws --version

                    echo "Checking Session Manager Plugin..."
                    session-manager-plugin --version
                '''
            }
        }

        stage('Validate Ansible Playbook') {
            steps {
                sh '''
                    ansible-playbook \
                    -i inventory/hosts.ini \
                    playbooks/configure-jenkins.yml \
                    --syntax-check
                '''
            }
        }

        stage('Configure Jenkins Server') {
            steps {
                sh '''
                    ansible-playbook \
                    -i inventory/hosts.ini \
                    playbooks/configure-jenkins.yml
                '''
            }
        }
    }
}
