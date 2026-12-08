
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

        stage('Validate Ansible Playbooks') {
            steps {
                sh '''
                    echo "Validating Jenkins playbook..."
                    ansible-playbook \
                    -i inventory/hosts.ini \
                    playbooks/configure-jenkins.yml \
                    --syntax-check

                    echo "Validating Java application playbook..."
                    ansible-playbook \
                    -i inventory/hosts.ini \
                    playbooks/configure-java-app.yml \
                    --syntax-check
                '''
            }
        }

        stage('Check Server Connectivity') {
            steps {
                sh '''
                    echo "Checking connectivity to all managed servers..."

                    ansible all \
                    -i inventory/hosts.ini \
                    -m ansible.builtin.ping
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

        stage('Configure Java Application Server') {
            steps {
                sh '''
                    ansible-playbook \
                    -i inventory/hosts.ini \
                    playbooks/configure-java-app.yml
                '''
            }
        }
    }
}

