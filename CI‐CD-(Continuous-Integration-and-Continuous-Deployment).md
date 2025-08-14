### How to setup Jenkins pipeline for Microservices project?
* Setup GitHub
* Setup GitHub **Webhook** to trigger Jenkins build. 
* Add Jenkins file at root dir. 
* If you are using mono repos, add a separate jenkinsfile under each service to separate the build pipeline for each one of those. [setup multibranch pipeline job in webhook].
* Push Code to Github, Jenkins will perform build and deployment.

  * **Webhook is a trigger, it notifies jenkins in real-time that something has changed (push PR, tag, etc.) and Jenkins can trigger the pipeline. It sends a JSON payload describing the event. Else without Webhook, jenkins will have to poll github every few minutes/sec but that will be slow.**
  * **Jenkins file tells what to do and pipeline is the actual CI-CD. So the pipeline is written in the jenkins file.**
----

As an **alternative**, jenkinsfile and similar structure can be created in completely separate repo outside of microservices repo, which is widely used in enterprise. Each job will load the file from the central repo.

* Setup Jenkins and install required plugins and tools:
   * Docker, Kubernetes CLI, Github Integration, Pipeline
   * Setup Pipeline job
   * Mention details about environment, stages(checkout, build, Tags with version (v1.0.3, v1.0.4-dev) and push to docker hub, Deploy to Dev etc).
   * Use v1.0.${BUILD_NUMBER} from Jenkins
   * Pipeline is primarily written in groovy, it can be written in a scripted and declarative way. **Declarative Pipeline is – cleaner, recommended**.
   * Scripted Pipeline – more flexible but harder to maintain.
   * We write shell scripts in groovy and from there we can call any external file written in any language for keeping the pipeline clean.

   * In a Jenkins Pipeline, you define the pipeline flow in Groovy, and under each stage, you can:
      * Run shell commands
      * Call external scripts (like Python, Java, Bash)
      * Run Ansible playbooks
      * Invoke tools, APIs, or CLI commands
         * steps {
           * sh 'python tests/run_tests.py'
            * sh """
            * ansible-playbook -i inventory/hosts.ini playbooks/deploy-k8s.yaml
            * ""”
          * }
* You can use ansible without jenkinsfile and groovy as well. Define a freestyle job and directly run ansible pipeline or shell script from there.
* During the build- Jenkins generates a build number. - ${env.BUILD_NUMBER}-${commit}
* Docker image needs a tag, which can be dynamically calculated via time based(date, commit id etc)-e.g. dev-v42, main-v103. 
* Once the build is completed, it can be deployed.
* Unit test cases can be part of pipeline stages (Junit)
* In the pipeline, there are stages defined and build number, tags are passed to make sure it deployed respective code to different environments, based on the version.
* pipeline{
   * stage('Calculate Tag') {
          * env.IMAGE_TAG = "${env.BUILD_NUMBER}-${commit}"
     * }
   * stage('Build & Push') {
      * docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} .
      * docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
    * }
   * stage('Deploy') {
        * sh "helm upgrade --install ${IMAGE_NAME} ./helm --set image.tag=${IMAGE_TAG}"
      * }
   * }

### What is Ansible ?
* It is a YAML-based automation tool. You can write -"playbooks" to define tasks in a human-readable, declarative way. 
* It is used for writing deployment scripts. It can also be used for Provisioning infrastructure, Configuration management, Application deployment. e.g. create EC2 instance(Provision Infra) and then configure App server(Configuration)
* If you have AWS CLI and run <ansible-playbook ec2-launch.yml>. It will provision infra in AWS.

### Can Ansible be used as an alternative to terraform?
* Yes, but both have different purposes.
* Terraform is used for infrastructure as code, while Ansible is used for configuration, deployment in general. Ansible has limited capability.

### How can we write deployment scripts in java/python which are called from Jenkins pipeline?
  * It can be a microservice which has request details env, version etc. in Json and execute that.
