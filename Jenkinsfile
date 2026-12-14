
pipeline {
    agent any

    stages {
        stage('Preparation environment') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'ubuntu-sudo-password',
                        variable: 'SUDO_PASS'
                    )
                ]) {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'ubuntu-ssh-key',
                        tags: 'deploy',
                        become: true,
                        extraVars: [
                            ansible_become_password: [
                                value: env.SUDO_PASS,
                                hidden: true
                            ]
                        ]
                    )
                }
            }
        }

        stage('Start applications') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'ubuntu-sudo-password',
                        variable: 'SUDO_PASS'
                    )
                ]) {
                    ansiblePlaybook(
                        playbook: 'firstPlaybook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'ubuntu-ssh-key',
                        tags: 'start',
                        become: true,
                        extraVars: [
                            ansible_become_password: [
                                value: env.SUDO_PASS,
                                hidden: true
                            ]
                        ]
                    )
                }
            }
        }
    }
}
