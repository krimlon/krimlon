pipeline {
  agent { label 'plex' }

  environment {
    REMOTE_HOST           = '169.150.223.196'
    REMOTE_USER           = 'kr1ml0n'
    REMOTE_MOVIES_REGULAR = '/home22/kr1ml0n/Movies/Regular/'
    REMOTE_MOVIES_KIDS    = '/home22/kr1ml0n/Movies/Kids/'
    LOCAL_MOVIES_REGULAR  = '/media/BigNas/Multimedia/Movies/Regular/'
    LOCAL_MOVIES_KIDS     = '/media/BigNas/Multimedia/Movies/Kids/'
    SSH_OPTS              = '-o StrictHostKeyChecking=no -o ConnectTimeout=15 -o ServerAliveInterval=15 -o ServerAliveCountMax=3'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  stages {
    stage('Connectivity Gate') {
      steps {
        sh '''#!/usr/bin/env bash
          set -euo pipefail
          echo "Checking SSH connectivity to ${REMOTE_HOST}:22..."
          if nc -z -w5 "${REMOTE_HOST}" 22; then
            echo "Connectivity gate passed: ${REMOTE_HOST}:22 is reachable."
          else
            echo "Connectivity gate failed: ${REMOTE_HOST}:22 is not reachable." >&2
            exit 1
          fi
        '''
      }
    }

    stage('Movie Sync (Sequential)') {
      steps {
        withCredentials([string(credentialsId: 'cp.password', variable: 'CP_PASSWORD')]) {
          script {
            def runSync = { String syncName, String remotePath, String localPath ->
              echo "Starting sync: ${syncName}"
              int rc = sh(
                returnStatus: true,
                script: """#!/usr/bin/env bash
                  set +e
                  sshpass -p \"${CP_PASSWORD}\" rsync -ravzP --remove-source-files \\
                    -e \"ssh ${SSH_OPTS}\" \\
                    \"${REMOTE_USER}@${REMOTE_HOST}:${remotePath}\" \\
                    \"${localPath}\"
                  exit_code=$?
                  echo \"rsync exit code: \${exit_code}\"
                  exit \${exit_code}
                """
              )

              if (rc == 0) {
                echo "${syncName} sync completed successfully."
              } else if (rc == 23 || rc == 24) {
                echo "${syncName} sync completed with non-fatal rsync code ${rc} (files vanished/partial transfer). Treating as success."
              } else if (rc == 255) {
                error("${syncName} sync failed with rsync code 255 (SSH connection/auth problem or timeout).")
              } else {
                error("${syncName} sync failed with rsync code ${rc}.")
              }
            }

            // Sequential one-at-a-time syncs
            runSync('Movies Regular', env.REMOTE_MOVIES_REGULAR, env.LOCAL_MOVIES_REGULAR)
            runSync('Movies Kids', env.REMOTE_MOVIES_KIDS, env.LOCAL_MOVIES_KIDS)
          }
        }
      }
    }
  }

  post {
    success {
      echo 'Movie sync pipeline completed successfully.'
    }
    failure {
      echo 'Movie sync pipeline failed. Review logs for connectivity/rsync details.'
    }
    always {
      cleanWs(deleteDirs: true, disableDeferredWipeout: true)
    }
  }
}
