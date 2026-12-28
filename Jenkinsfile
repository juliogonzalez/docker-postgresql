import java.util.Collections

def repoUrl = 'https://github.com/juliogonzalez/docker-postgresql.git'
def dockerCredsId = 'jenkinsjuliogonzalez-dockerhub'
def notifyEmailCredsId = 'update-pipelines-notify-email'
// Same file manage_images sources. Extended Choice Parameter evaluates it on the
// controller when rendering the parameters form, so it is read from the repo by URL.
def propsFile = 'https://raw.githubusercontent.com/juliogonzalez/docker-postgresql/master/postgresql.properties'

def forceBuild = (env.FORCE ?: 'false').toBoolean()
def skipUpdate = (env.SKIP_UPDATE ?: 'false').toBoolean()
def runPromote = (env.PROMOTE ?: 'false').toBoolean()
def runPublish = (env.PUBLISH ?: 'false').toBoolean()
// TODO: Change to master before merging!
def gitRef = env.GIT_REF ?: 'pipelines'

// When parameters are not set (e.g. first build, before the job knows its
// parameters), fall back to everything supported in postgresql.properties at gitRef
def pgVersRaw = env.PG_VERS
def distrosRaw = env.DISTROS
if (!pgVersRaw || !distrosRaw) {
  def supported = readSupportedFromRepo(repoUrl, gitRef)
  pgVersRaw = pgVersRaw ?: supported.SUPPORTEDPGVERS
  distrosRaw = distrosRaw ?: supported.SUPPORTEDDISTROS
}
def pgVersions = (pgVersRaw ?: '').split(',').collect { it.trim() }.findAll { it }
def distros = (distrosRaw ?: '').split(',').collect { it.trim() }.findAll { it }
if (!pgVersions || !distros) {
  error "No PostgreSQL versions or distributions to build (PG_VERS='${pgVersRaw}', DISTROS='${distrosRaw}')"
}

// Shared map across parallel branches and stages (avoids CPS MissingPropertyException)
updateResults = Collections.synchronizedMap([:])

properties([
  buildDiscarder(logRotator(numToKeepStr: '7', artifactNumToKeepStr: '31')),
  disableConcurrentBuilds(),
  pipelineTriggers([cron('H H(19-20) * * *')]),
  parameters([
    string(name: 'GIT_REF', defaultValue: 'master', description: 'Git branch, tag, or commit'),
    [
      $class: 'ExtendedChoiceParameterDefinition',
      name: 'PG_VERS',
      type: 'PT_CHECKBOX',
      description: 'PostgreSQL versions to build',
      propertyFile: propsFile,
      propertyKey: 'SUPPORTEDPGVERS',
      defaultPropertyFile: propsFile,
      defaultPropertyKey: 'SUPPORTEDPGVERS',
      multiSelectDelimiter: ',',
      quoteValue: false,
      saveJSONParameterToFile: false,
      visibleItemCount: 5
    ],
    [
      $class: 'ExtendedChoiceParameterDefinition',
      name: 'DISTROS',
      type: 'PT_CHECKBOX',
      description: 'Target Linux distributions',
      propertyFile: propsFile,
      propertyKey: 'SUPPORTEDDISTROS',
      defaultPropertyFile: propsFile,
      defaultPropertyKey: 'SUPPORTEDDISTROS',
      multiSelectDelimiter: ',',
      quoteValue: false,
      saveJSONParameterToFile: false,
      visibleItemCount: 5
    ],
    booleanParam(name: 'FORCE', defaultValue: false, description: 'Force recreate in update stage'),
    booleanParam(name: 'SKIP_UPDATE', defaultValue: false, description: 'Skip Update stage (for promote/publish-only rebuilds)'),
    booleanParam(name: 'PROMOTE', defaultValue: false, description: 'Run Promote stage'),
    booleanParam(name: 'PUBLISH', defaultValue: false, description: 'Run Publish stage')
  ])
])

timestamps {
  ansiColor('xterm') {
    try {
      stage('Update') {
        if (skipUpdate) {
          echo "Skipping Update (SKIP_UPDATE=true)."
          return
        }
        def branches = buildMatrixBranches('update', pgVersions, distros, repoUrl, gitRef, updateResults) { currentPg, currentDistro, key, logFile ->
          def action = forceBuild ? 'create' : 'update'
          sh """
            set -euo pipefail
            ./manage_images --action=${action} --versions=${currentPg} --distributions=${currentDistro} 2>&1 | tee "${logFile}"
          """
          archiveArtifacts artifacts: "${logFile}", fingerprint: true, allowEmptyArchive: true
          def content = fileExists(logFile) ? readFile(logFile) : ''
          updateResults[key] = [ok: true, requiresUpdate: content.contains('REQUIRING UPDATE')]
        }
        branches.failFast = false
        parallel branches

        def updatedKeys = updateResults.findAll { k, v -> v?.requiresUpdate }.keySet().toList().sort()
        def failedKeys = updateResults.findAll { k, v -> v?.ok == false }.keySet().toList().sort()
        if (updatedKeys) {
          def summaryList = updatedKeys.collect { " - ${it}" }.join('\n')
          def failedSection = failedKeys
            ? "\n\nFailed combinations (${failedKeys.size()}):\n" + failedKeys.collect { " - ${it}" }.join('\n')
            : ''
          def subjectSuffix = failedKeys ? " (${updatedKeys.size()} updated, ${failedKeys.size()} failed)" : " (${updatedKeys.size()})"
          def triggerPageUrl = "${env.BUILD_URL}rebuild/" // Fallback if Rebuild plugin isn't installed: "${env.JOB_URL}build"

          notifyEmail(
            notifyEmailCredsId,
            "${env.JOB_NAME} updated docker images${subjectSuffix}",
            """The following combinations reported REQUIRING UPDATE:
${summaryList}${failedSection}

Build & archived logs: ${env.BUILD_URL}
View: ${env.JENKINS_URL}view/postgresql-ci-images/

To promote & publish in a single rebuild, open:
${triggerPageUrl}

Parameters to set:
 - GIT_REF: ${gitRef}
 - PG_VERS: ${pgVersions.join(',')}
 - DISTROS: ${distros.join(',')}
 - SKIP_UPDATE: true
 - PROMOTE: true
 - PUBLISH: true"""
          )
        }
      }

      stage('Promote') {
        if (!runPromote) {
          echo "Skipping Promote (PROMOTE=false)."
          return
        }
        def branches = buildMatrixBranches('promote', pgVersions, distros, repoUrl, gitRef, updateResults) { currentPg, currentDistro, key, logFile ->
          if (updateResults[key]?.ok == false) {
            echo "Skipping ${key} in Promote because Update failed."
            return
          }
          sh """
            set -euo pipefail
            ./manage_images --action=promote --versions=${currentPg} --distributions=${currentDistro} 2>&1 | tee "${logFile}"
          """
          archiveArtifacts artifacts: "${logFile}", fingerprint: true, allowEmptyArchive: true
        }
        branches.failFast = false
        parallel branches
      }

      stage('Publish') {
        if (!runPublish) {
          echo "Skipping Publish (PUBLISH=false)."
          return
        }
        def branches = buildMatrixBranches('publish', pgVersions, distros, repoUrl, gitRef, updateResults) { currentPg, currentDistro, key, logFile ->
          if (updateResults[key]?.ok == false) {
            echo "Skipping ${key} in Publish because Update failed."
            return
          }
          withCredentials([usernamePassword(
            credentialsId: dockerCredsId,
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
          )]) {
            sh """
              set -euo pipefail
              ./manage_images --action=publish --versions=${currentPg} --distributions=${currentDistro} --username="\${DOCKER_USER}" --password="\${DOCKER_PASS}" 2>&1 | tee "${logFile}"
            """
          }
          archiveArtifacts artifacts: "${logFile}", fingerprint: true, allowEmptyArchive: true
        }
        branches.failFast = false
        parallel branches
      }
    } catch (err) {
      def failedKeys = updateResults.findAll { k, v -> v?.ok == false }.keySet().toList().sort()
      def failedSection = failedKeys
        ? "\n\nFailed combinations (${failedKeys.size()}):\n" + failedKeys.collect { " - ${it}" }.join('\n')
        : ''
      try {
        notifyEmail(
          notifyEmailCredsId,
          "${env.JOB_NAME} docker image update failed",
          "Failed with: ${err}${failedSection}\nSee ${env.BUILD_URL}"
        )
      } catch (mailErr) {
        echo "Failed to send failure email: ${mailErr}"
      }
      throw err
    } finally {
      node('docker-image-builder') {
        cleanupWorkspace()
      }
    }
  }
}

def buildMatrixBranches(String phase, List pgList, List distroList, String url, String ref, Map results, Closure body) {
  def branches = [:]
  for (pg in pgList) {
    for (distro in distroList) {
      def key = "pg${pg}-${distro}"
      def currentPg = pg
      def currentDistro = distro
      branches[key] = {
        node('docker-image-builder') {
          ws("workspace/${env.BUILD_TAG}-${phase}-${key}") {
            try {
              checkoutRepo(url, ref)
              def logDir = 'ci-logs'
              def logFile = "${logDir}/${phase}-${key}.log"
              sh """
                set -euo pipefail
                mkdir -p "${logDir}"
              """
              body(currentPg, currentDistro, key, logFile)
            } catch (err) {
              if (phase == 'update') {
                results[key] = [ok: false, requiresUpdate: false]
              }
              throw err
            } finally {
              cleanupWorkspace()
            }
          }
        }
      }
    }
  }
  return branches
}

def cleanupWorkspace() {
  try {
    cleanWs()
  } catch (ignored) {
    deleteDir()
  }
}

def notifyEmail(String credsId, String subject, String body) {
  withCredentials([string(credentialsId: credsId, variable: 'NOTIFY_TO')]) {
    def recipient = env.NOTIFY_TO?.trim()
    if (!recipient) {
      error "Credential '${credsId}' is empty"
    }
    emailext(
      subject: subject,
      body: body,
      to: recipient
    )
  }
}

def readSupportedFromRepo(String url, String ref) {
  def content = ''
  node('docker-image-builder') {
    ws("workspace/${env.BUILD_TAG}-props") {
      try {
        checkoutRepo(url, ref)
        content = readFile('postgresql.properties')
      } finally {
        cleanupWorkspace()
      }
    }
  }
  return parseProperties(content)
}

// Minimal KEY=VALUE parser, matching what manage_images can source from bash
def parseProperties(String content) {
  def props = [:]
  for (line in content.readLines()) {
    def l = line.trim()
    if (!l || l.startsWith('#')) {
      continue
    }
    def idx = l.indexOf('=')
    if (idx > 0) {
      props[l.substring(0, idx).trim()] = l.substring(idx + 1).trim().replaceAll(/^["']|["']$/, '')
    }
  }
  return props
}

def checkoutRepo(String url, String ref) {
  deleteDir()
  checkout([
    $class: 'GitSCM',
    branches: [[name: ref]],
    extensions: [
      [$class: 'CloneOption', depth: 1, shallow: true, noTags: false]
    ],
    userRemoteConfigs: [[url: url]]
  ])
}
